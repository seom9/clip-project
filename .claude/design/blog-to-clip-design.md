# 블로그 → 네이버 클립 생성기 (ClipMaker) 설계 문서

## 0. 요약

- **목적**: 내 네이버 블로그 글 URL을 넣으면 세로형(9:16) 클립 영상(mp4)을 만든다.
- **형태**: Spring Boot 기반 CLI, 실행 가능한 jar로 배포 (`java -jar clipmaker.jar ...`)
- **흐름**: **2단계 분리**. ① 대본 생성 → 사람이 검수/수정 → ② 영상 렌더링
- **업로드**: 자동화하지 않음. 완성된 mp4를 네이버 클립에 수동 업로드
- **역할 분담**: Claude는 대본과 장면 구성만 맡고, 음성은 TTS가, 영상은 ffmpeg가 만든다.

---

## 1. 요구사항

| 구분 | 내용 |
|---|---|
| 입력 | 본인 네이버 블로그 글 URL |
| 중간 산출물 | `script.json` (장면별 대본, 사람이 편집 가능) |
| 최종 산출물 | `clip.mp4` (1080x1920, 자막과 나레이션 포함) |
| 실행 환경 | 로컬 PC, JDK 17+, ffmpeg 설치 필요 |
| 개발 환경 | IntelliJ IDEA, Gradle(또는 Maven), Spring Boot 3.x |
| 비기능 | API 키는 환경변수로 관리, 재실행 시 이미 받은 리소스 재사용(캐시) |

---

## 2. 전체 파이프라인

```
[1단계: script 명령]
 블로그 URL
   ↓ (A) BlogCrawler     : 본문 텍스트 + 이미지 URL 추출, 이미지 다운로드
   ↓ (B) ScriptGenerator : Claude API → 장면 JSON 생성
   ↓
 workspace/{logNo}/script.json   ← ★ 사람이 열어서 검수/수정

[2단계: render 명령]
 script.json
   ↓ (C) TtsService      : 장면별 나레이션 mp3 생성
   ↓ (D) VideoRenderer   : ffmpeg로 장면 영상 생성 → 이어붙이기 → 자막/BGM
   ↓
 workspace/{logNo}/clip.mp4
```

### 왜 2단계로 나누는가 (설계 근거)

- **비용**: Claude와 TTS 호출은 유료다. 대본이 마음에 들지 않을 때 영상까지 다시 만들지 않도록, 비싼 단계 사이에 **사람 확인 지점**을 둔다.
- **재현성**: `script.json`이 단일 진실 공급원(Single Source of Truth)이 된다. 같은 JSON이면 항상 같은 영상이 나온다.
- **디버깅**: 문제가 생기면 대본 단계인지 렌더 단계인지 파일 하나로 바로 구분할 수 있다.

---

## 3. CLI 명령 설계

```bash
# 1단계: 대본 생성
java -jar clipmaker.jar script https://blog.naver.com/{아이디}/{글번호}

# (사람이 workspace/{글번호}/script.json 검수/수정)

# 2단계: 영상 렌더링
java -jar clipmaker.jar render {글번호}

# 선택: 대본만 다시 생성 (프롬프트 수정 후)
java -jar clipmaker.jar script {URL} --force
```

구현 방식은 두 가지 중에서 고른다.

| 방식 | 장점 | 단점 |
|---|---|---|
| `CommandLineRunner` + 직접 인자 파싱 | 의존성이 없고 단순하다 | 명령이 늘어나면 파싱 코드가 지저분해진다 |
| **picocli + picocli-spring-boot-starter** (권장) | 서브커맨드, 옵션, 도움말 자동 생성 | 의존성 1개 추가 |

> Spring Shell은 대화형 셸용이라, "한 번 실행하고 종료"하는 배치형 CLI에는 과하다.

**주의**: 웹 서버가 필요 없으므로 `spring-boot-starter-web`은 넣지 않는다. 또는 `spring.main.web-application-type=none`으로 설정한다. 넣으면 jar를 실행할 때마다 톰캣이 뜬다.

---

## 4. 패키지 구조

```
com.seom.clipmaker
├── ClipMakerApplication.java
├── cli
│   ├── RootCommand.java          // picocli 루트
│   ├── ScriptCommand.java        // script 서브커맨드
│   └── RenderCommand.java        // render 서브커맨드
├── crawler
│   ├── BlogCrawler.java          // Jsoup 기반
│   └── BlogPost.java             // record: title, paragraphs, imageUrls
├── script
│   ├── ScriptGenerator.java      // Claude API 호출
│   ├── PromptTemplates.java
│   └── model
│       ├── ClipScript.java       // record: title, hook, scenes
│       └── Scene.java            // record: no, image, narration, caption
├── tts
│   ├── TtsService.java           // 인터페이스
│   └── ClovaTtsService.java      // 구현체 (교체 가능)
├── video
│   ├── VideoRenderer.java
│   └── FfmpegRunner.java         // ProcessBuilder 래퍼
└── config
    └── ClipMakerProperties.java  // @ConfigurationProperties
```

`TtsService`를 인터페이스로 둔 이유는 CLOVA, Google, ElevenLabs 등 업체를 바꿔도 렌더 로직을 건드리지 않기 위해서다(전략 패턴, DIP).

---

## 5. 컴포넌트 상세

### (A) BlogCrawler

- 라이브러리: **Jsoup**
- 추출 대상: 제목, 본문 문단 텍스트, 본문 이미지 URL
- 이미지는 `workspace/{logNo}/images/img_01.jpg` 형식으로 저장
- 요청 사이에 지연을 두고 User-Agent를 지정한다.

> **⚠ 확인 과제 (직접 확인할 것)**
> `blog.naver.com/{id}/{logNo}`를 그대로 `Jsoup.connect()`하면 본문이 거의 비어서 온다.
> 브라우저 F12 → Elements에서 본문이 **어떤 태그 안에** 들어 있는지,
> 그 태그의 `src`가 가리키는 URL이 무엇인지 확인한 뒤 크롤러의 실제 요청 URL을 정한다.
> (힌트: 결재창을 띄울 때 많이 쓰는 그 태그)
> 모바일 URL(`m.blog.naver.com`) 구조도 함께 비교해 볼 것.

- 본문 셀렉터는 스마트에디터 버전에 따라 다를 수 있으므로 **셀렉터를 설정 파일로 분리**한다.

### (B) ScriptGenerator: Claude API

- 호출 방식: Anthropic 공식 Java SDK(`com.anthropic:anthropic-java`) 또는 Spring `RestClient`로 Messages API 직접 호출
- 모델명과 max_tokens는 `application.yml`에서 관리한다(하드코딩 금지).
- **출력은 반드시 JSON 스키마로 강제한다.** 설명 문장 없이 JSON만 받도록 프롬프트를 쓰고, 받은 뒤 Jackson으로 역직렬화해 검증한다. 실패하면 1회 재시도한다.

**프롬프트 골격**

```
너는 블로그 글을 30~50초 분량의 세로형 숏폼 대본으로 바꾸는 작가다.
규칙:
- 첫 장면(hook)은 3초 안에 시청자의 호기심을 끄는 한 문장
- 장면은 5~8개, 각 나레이션은 1~2문장(약 5~7초 분량)
- 각 장면에는 제공된 이미지 목록 중 하나를 지정
- caption은 화면에 띄울 15자 이내 핵심 문구
- 원문에 없는 사실은 만들지 말 것
- 아래 JSON 스키마로만 응답

[이미지 목록]
img_01.jpg: (alt 또는 주변 문단)
...
[본문]
...
```

### script.json 스키마 (검수 대상)

```json
{
  "postId": "223xxxxxxx",
  "title": "글 제목",
  "voice": "nara",
  "scenes": [
    {
      "no": 1,
      "image": "img_03.jpg",
      "narration": "이 카페, 웨이팅 2시간인데도 가는 이유가 있습니다.",
      "caption": "웨이팅 2시간의 이유"
    },
    {
      "no": 2,
      "image": "img_01.jpg",
      "narration": "...",
      "caption": "..."
    }
  ],
  "bgm": "bgm/calm_01.mp3"
}
```

**검수할 때 볼 것**: 사실 오류, 어색한 말투, 이미지와 문장의 매칭, 장면 순서. 사람이 수정한 JSON을 그대로 render에 넣는다.

### (C) TtsService

| 후보 | 특징 |
|---|---|
| **NAVER Cloud CLOVA Voice** | 한국어 음색이 자연스럽고 네이버 생태계와 톤이 맞는다 |
| Google Cloud TTS | 안정적이고 무료 사용량이 있다 |
| ElevenLabs | 품질이 높지만 비용이 든다 |

- 장면별로 `audio/scene_01.mp3`를 생성한다.
- 생성된 음성 길이(ffprobe로 측정)가 **해당 장면의 영상 길이**가 된다. 즉 음성이 타임라인을 결정한다.
- 가격과 무료 사용량은 개발 시점에 각 서비스 페이지에서 확인할 것.

### (D) VideoRenderer: ffmpeg

Java에서는 `ProcessBuilder`로 ffmpeg를 호출한다(외부 프로세스 방식이 가장 단순하고 안정적이다).

장면 하나를 만드는 예 (이미지 + 음성 + 줌인 + 자막):

```bash
ffmpeg -y -loop 1 -i images/img_03.jpg -i audio/scene_01.mp3 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,\
zoompan=z='min(zoom+0.0008,1.15)':d=1:s=1080x1920:fps=30,\
drawtext=fontfile=fonts/NanumSquareB.ttf:text='웨이팅 2시간의 이유':\
fontsize=72:fontcolor=white:borderw=4:bordercolor=black:x=(w-tw)/2:y=h*0.75" \
  -c:v libx264 -preset veryfast -pix_fmt yuv420p -c:a aac -shortest \
  scenes/scene_01.mp4
```

이후 단계:

1. 모든 `scene_XX.mp4`를 concat demuxer로 이어 붙인다.
2. BGM을 낮은 볼륨으로 믹싱한다(`amix`, 나레이션 대비 약 -18dB).
3. 결과를 `clip.mp4`로 저장한다.

**구현 시 주의**

- ffmpeg의 stdout과 stderr를 **반드시 소비**해야 한다(`redirectErrorStream(true)` + 읽기). 안 읽으면 버퍼가 차서 프로세스가 멈춘다.
- 종료 코드가 0이 아니면 예외를 던지고 stderr 마지막 부분을 로그로 남긴다.
- 자막 텍스트에 `'`, `:` 같은 특수문자가 있으면 drawtext 이스케이프가 필요하다. 또는 `textfile=` 옵션으로 파일에서 읽게 한다(권장).
- 한글 폰트 파일 경로를 명시해야 한다. 폰트 라이선스(나눔 폰트 등)도 확인할 것.

---

## 6. 설정 (application.yml)

```yaml
spring:
  main:
    web-application-type: none
    banner-mode: off

clipmaker:
  workspace: ./workspace
  ffmpeg-path: ffmpeg
  font-path: ./fonts/NanumSquareB.ttf
  video:
    width: 1080
    height: 1920
    fps: 30
  claude:
    api-key: ${ANTHROPIC_API_KEY}
    model: ${CLAUDE_MODEL}        # 사용할 모델명을 환경변수로
    max-tokens: 2000
  tts:
    provider: clova
    client-id: ${NCP_CLIENT_ID}
    client-secret: ${NCP_CLIENT_SECRET}
  crawler:
    content-selector: "div.se-main-container"   # 실제 확인 후 수정
    delay-ms: 1000
```

API 키는 절대 yml에 직접 쓰지 않고 git에도 올리지 않는다.

---

## 7. workspace 디렉터리 구조

```
workspace/
└── 223xxxxxxx/
    ├── post.json          # 크롤링 원문 (재생성 시 캐시)
    ├── images/
    ├── script.json        # ★ 검수 대상
    ├── audio/
    ├── scenes/
    └── clip.mp4           # 최종 결과
```

---

## 8. 빌드와 배포

```bash
./gradlew bootJar
# build/libs/clipmaker-0.0.1.jar

java -jar clipmaker-0.0.1.jar script https://blog.naver.com/...
```

- 실행 PC에 ffmpeg가 설치되어 있어야 한다(PATH 또는 `ffmpeg-path` 설정).
- 시작할 때 ffmpeg 존재 여부와 API 키 환경변수를 점검하고, 없으면 친절한 에러 메시지를 출력한다(fail-fast).

---

## 9. 개발 순서 (MVP 마일스톤)

| 단계 | 목표 | 완료 기준 |
|---|---|---|
| M1 | 프로젝트 골격 + picocli 서브커맨드 | `script`, `render`가 로그만 찍고 종료 |
| M2 | BlogCrawler | `post.json`과 이미지가 저장됨 (★ iframe 확인 과제 해결) |
| M3 | ScriptGenerator | 유효한 `script.json` 생성, 파싱 실패 시 재시도 |
| M4 | ffmpeg 단일 장면 | 이미지 1장 + 무음 → 9:16 mp4 |
| M5 | TTS 연동 | 장면별 mp3, 길이 측정 |
| M6 | 전체 렌더 | 장면 합치기 + 자막 + BGM → `clip.mp4` |
| M7 | 마감 | 에러 처리, 캐시, `--force`, README |

> 팁: M4(ffmpeg)를 M3보다 먼저 해도 된다. 가장 불확실한 부분부터 검증하는 것이 리스크를 줄이는 방법이다.

---

## 10. 제약과 주의사항

- **저작권**: 본인 블로그의 본인 글과 사진만 사용한다. BGM과 폰트도 상업적 이용이 가능한 라이선스인지 확인한다.
- **업로드**: 네이버 클립은 공식 업로드 API가 공개되어 있지 않은 것으로 파악된다(개발 시점에 재확인). 브라우저 자동화 업로드는 약관과 계정 리스크가 있으므로 수동 업로드를 원칙으로 한다.
- **AI 생성 콘텐츠 표기**: 플랫폼 정책상 AI 활용 표기 요구가 있는지 업로드 전에 확인한다.
- **크롤링 매너**: 요청 간격을 지키고 동일 글은 캐시를 사용한다.
- **비용**: Claude와 TTS 호출량을 로그로 남겨 글 1건당 비용을 파악한다.
