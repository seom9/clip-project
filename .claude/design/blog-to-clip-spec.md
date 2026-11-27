# ClipMaker 상세 설계 (구체화본)

> 원안: `blog-to-clip-design.md`. 이 문서는 원안에서 열려 있던 선택지를 확정하고, 구현할 때 필요한 수준까지 내린 것이다.
> 원안과 다른 부분은 **[변경]**, 구현하면서 실제로 확인해야 하는 부분은 **[검증]**으로 표시한다.

---

## 0. 결정 기록 (Q&A)

| # | 질문 | 결정 | 근거·영향 |
|---|---|---|---|
| Q1 | 빌드 도구·스택 | **Gradle(Kotlin DSL) + Spring Boot 4.x + JDK 25** | 현재 IntelliJ 프로젝트의 JDK 25를 그대로 쓴다. 원안의 "JDK 17+, Boot 3.x"는 변경 **[변경]** |
| Q2 | TTS | **NAVER Cloud CLOVA Voice** | `TtsService` 인터페이스 뒤에 두므로 나중에 교체할 수 있다 |
| Q3 | 크롤러 iframe 과제 | **답을 설계에 반영** | §4.1 참고 |
| Q4 | 이번 결과물 범위 | 설계 문서만 작성 | 코드는 M1부터 따로 진행 |
| Q5 | 자막 | **caption(상단 핵심문구) + 나레이션 전문 자막(하단)** | drawtext 대신 ASS 자막으로 바꾼다 **[변경]** (§4.4) |
| Q6 | BGM | **항상 필수** | 기본 BGM 파일을 설정에 둔다. 파일이 없으면 render 시작 시점에 실패한다 |
| Q7 | 이미지 부족 | **같은 이미지 재사용 허용, `image: null`이면 단색 배경** | 이미지가 0장인 글도 영상을 만들 수 있다 |
| Q8 | 부가 요소 | **블로그명 워터마크**만 넣는다 (아웃트로 없음) | |
| Q9 | Claude에 이미지 전달 | **이미지 자체를 전송(vision)** | alt가 비어 있는 경우가 많아서. 비용이 늘어나므로 장수 상한을 둔다 **[변경]** |
| Q10 | Claude 모델 | 기본값 `claude-opus-5-5`, `CLAUDE_MODEL` 환경변수로 덮어쓸 수 있음 | 원안은 환경변수만 있었음. 기본값을 추가 **[변경]** |

---

## 1. 기술 스택

| 항목 | 선택 | 비고 |
|---|---|---|
| 언어 | Java 25 | record, sealed interface, pattern matching을 적극 사용 |
| 프레임워크 | Spring Boot 4.x (`spring-boot-starter`만 사용, web 없음) | `web-application-type: none` |
| CLI | picocli 4.7.x + `picocli-spring-boot-starter` | **[검증]** starter가 Boot 4와 호환되는지 M1에서 확인. 안 되면 `IFactory`를 직접 구현(ApplicationContext에서 빈을 꺼내는 10줄 정도)으로 대체 |
| HTML 파싱 | Jsoup 1.18+ | |
| Claude | `com.anthropic:anthropic-java` (공식 SDK) | 원안의 RestClient 직접 호출 안은 버린다 |
| HTTP (CLOVA·이미지 다운로드) | Spring `RestClient` (JDK HttpClient 기반) | |
| JSON | Jackson | **[검증]** Boot 4는 Jackson 3(`tools.jackson.*`)이 기본이고 anthropic-java는 Jackson 2(`com.fasterxml.*`)를 쓴다. 둘이 공존해도 되지만, 우리 코드(`script.json` 입출력)는 한쪽으로 통일한다 |
| 영상 | 외부 ffmpeg/ffprobe (`ProcessBuilder`) | libass가 포함된 빌드여야 한다(`ffmpeg -filters`에 `subtitles`가 있는지 확인) |
| 테스트 | JUnit 5 + AssertJ, 크롤러는 저장해 둔 HTML fixture로 테스트 | |

**Gradle 핵심 설정**

```kotlin
plugins {
    java
    id("org.springframework.boot") version "4.0.x"
    id("io.spring.dependency-management") version "1.1.x"
}
java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    implementation("info.picocli:picocli-spring-boot-starter:4.7.x")
    implementation("org.jsoup:jsoup:1.18.x")
    implementation("com.anthropic:anthropic-java:3.3.0")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}
tasks.bootJar { archiveFileName = "clipmaker.jar" }
```

기존 `src/Main.java`, `clip-project.iml`, `untitled/`는 M1에서 지우고 `src/main/java/com/seom/clipmaker/...` 구조로 옮긴다.

---

## 2. CLI 명세

```
clipmaker script <blogUrl> [--force] [--max-images=15]
clipmaker render <logNo>   [--force-tts] [--keep-temp]
clipmaker check                                  # 환경 점검만 수행
```

| 명령 | 동작 | 종료 코드 |
|---|---|---|
| `script` | 크롤링 → 이미지 저장 → Claude 호출 → `script.json` 저장. `script.json`이 이미 있으면 덮어쓰지 않고 중단(사람이 수정한 내용 보호). `--force`를 주면 기존 파일을 `script.<timestamp>.bak.json`으로 백업한 뒤 다시 생성 | 0 성공 / 2 입력 오류 / 3 외부 API 오류 / 4 환경 오류 |
| `render` | `script.json` 검증 → TTS(캐시 사용) → 장면 렌더 → 이어붙이기 → 자막·BGM → `clip.mp4` | 위와 같음 + 5 ffmpeg 실패 |
| `check` | ffmpeg·ffprobe·libass 존재, 폰트·기본 BGM 파일 존재, API 키 환경변수 설정 여부 점검 | |

- URL은 `blog.naver.com/{id}/{logNo}`, `m.blog.naver.com/{id}/{logNo}`, `blog.naver.com/PostView.naver?blogId=..&logNo=..` 세 형태를 모두 받는다. 형태가 맞지 않으면 종료 코드 2.
- fail-fast: 각 명령은 시작할 때 자신에게 필요한 항목만 점검한다. `script`는 Claude 키, `render`는 ffmpeg·폰트·BGM·CLOVA 키.

---

## 3. 데이터 모델

### 3.1 `post.json` (크롤링 결과, 캐시)

```json
{
  "blogId": "myid",
  "logNo": "223xxxxxxx",
  "blogName": "내 블로그 이름",
  "title": "글 제목",
  "paragraphs": ["문단1", "문단2"],
  "images": [
    { "file": "img_01.jpg", "sourceUrl": "https://postfiles.pstatic.net/...", "alt": "", "context": "바로 앞 문단 일부" }
  ],
  "crawledAt": "2026-11-27T10:00:00+09:00"
}
```

### 3.2 `script.json` (검수 대상, 단일 진실 공급원)

```json
{
  "postId": "223xxxxxxx",
  "title": "글 제목",
  "voice": { "speaker": "nara", "speed": 0, "pitch": 0 },
  "bgm": { "file": "bgm/calm_01.mp3", "volumeDb": -18 },
  "watermark": "@내 블로그 이름",
  "scenes": [
    {
      "no": 1,
      "image": "img_03.jpg",
      "narration": "이 카페, 웨이팅 2시간인데도 가는 이유가 있습니다.",
      "caption": "웨이팅 2시간의 이유"
    },
    { "no": 2, "image": null, "narration": "...", "caption": "..." }
  ]
}
```

**[변경]** 원안 대비 바뀐 점:
- `voice`, `bgm`을 객체로 바꿨다(속도·볼륨을 장면 단위가 아니라 영상 단위로 조정).
- `watermark`를 추가했다. 기본값은 `post.blogName`이고 사람이 고칠 수 있다.
- `image: null`을 허용한다(단색 배경).

`voice`, `bgm`, `watermark`는 Claude가 만들지 않는다. `script` 명령이 설정 기본값으로 채워 넣는다.

### 3.3 `script.json` 검증 규칙 (`ScriptValidator`)

render 시작 시점과 Claude 응답 직후, 두 번 실행한다.

| 규칙 | 위반 시 |
|---|---|
| `scenes`가 1개 이상, `no`가 1부터 연속 | 에러 |
| `image`가 null이거나 `images/` 안에 실제로 있는 파일 | 에러 |
| `narration`이 비어 있지 않고 300자 이하 | 에러 |
| `caption`이 15자 이하 | 경고 (사람이 의도한 것일 수 있음) |
| 장면 수 5~8개 | 경고 |
| 예상 길이(나레이션 글자 수 ÷ 초당 약 7자) 30~50초 | 경고 |
| `bgm.file`이 존재 | 에러 |

에러는 목록 전체를 한 번에 출력한다(첫 번째 에러에서 멈추지 않는다).

---

## 4. 컴포넌트 상세

### 4.1 BlogCrawler (Q3 답)

**왜 본문이 비어서 오는가**: PC 페이지 `blog.naver.com/{id}/{logNo}`는 껍데기일 뿐이고, 실제 본문은 `<iframe id="mainFrame" src="/PostView.naver?blogId={id}&logNo={logNo}&...">` 안에서 따로 로드된다. Jsoup은 iframe을 따라가지 않으므로 껍데기만 받게 된다.

**요청 URL 결정**: 모바일 페이지를 기본으로 쓴다.

| 후보 | 장점 | 단점 |
|---|---|---|
| **`https://m.blog.naver.com/{id}/{logNo}`** (기본) | iframe 없이 본문이 그대로 들어 있다 | 모바일 UA가 필요할 수 있다 |
| `https://blog.naver.com/PostView.naver?blogId={id}&logNo={logNo}` (대체) | iframe의 src를 직접 요청. PC 마크업과 같다 | 파라미터 구조가 바뀔 위험 |

두 URL 모두 `CrawlerProperties`에 템플릿으로 두고, 첫 번째에서 본문 셀렉터가 매치되지 않으면 두 번째로 재시도한다.

**셀렉터 (설정으로 분리)**

```yaml
crawler:
  url-templates:
    - "https://m.blog.naver.com/{blogId}/{logNo}"
    - "https://blog.naver.com/PostView.naver?blogId={blogId}&logNo={logNo}"
  selectors:
    container: ["div.se-main-container", "div#postViewArea"]   # 스마트에디터 ONE / 구버전
    title: ["div.se-title-text", "h3.se_textarea", "meta[property=og:title]"]
    paragraph: ["div.se-module-text p.se-text-paragraph"]
    image: ["div.se-module-image img", "img.se-image-resource"]
    blog-name: ["meta[property=og:site_name]"]   # [검증] 실제 블로그명이 들어 있는지
```

각 항목은 리스트이고 앞에서부터 처음 매치되는 셀렉터를 쓴다.

**이미지 추출 [검증]**
- 지연 로딩 때문에 `src`에 흐린 썸네일(`?type=w80_blur`)이 들어 있는 경우가 있다. `data-lazy-src`를 우선 쓰고, `type` 쿼리 파라미터를 `w966`으로 바꿔 원본에 가까운 크기를 받는다.
- `postfiles.pstatic.net`은 Referer를 검사할 수 있으므로 `Referer: https://blog.naver.com/`을 붙여 요청한다.
- 스티커, 지도, 링크 카드 썸네일은 제외한다(`se-module-sticker`, `se-module-map`, `se-module-oglink` 안의 img).
- 저장 이름은 본문 등장 순서대로 `img_01.jpg`부터 붙인다. 확장자는 Content-Type으로 정한다.
- `context`: 이미지 바로 앞 문단의 앞부분 100자. vision을 쓰더라도 Claude에게 보조 정보로 준다.

**매너**: 요청 사이에 `delay-ms`(기본 1000ms) 지연, User-Agent 지정, `post.json`이 있으면 크롤링을 건너뛴다(`--force`일 때만 다시 크롤링).

### 4.2 ScriptGenerator (Claude, vision) [변경]

**요청 구성**

```
system: 작가 역할 + 규칙 (원안 프롬프트 골격 유지)
user:   [텍스트] 제목, 본문 전문
        [이미지] img_01.jpg  ← 라벨 텍스트 블록
        [이미지 블록] (base64)
        [이미지] img_02.jpg
        [이미지 블록]
        ...
```

- 이미지마다 바로 앞에 파일명 텍스트 블록을 둔다. 그래야 Claude가 장면의 `image` 값으로 정확한 파일명을 쓴다.
- 이미지는 보내기 전에 긴 변 1024px로 줄여서 JPEG로 다시 인코딩한다(`ImageIO`). 원본은 렌더용으로 그대로 둔다.
- 이미지 장수 상한은 `--max-images`(기본 15)이다. 넘으면 본문 등장 순서에서 균등하게 골라 보낸다. 보내지 않은 이미지도 목록에는 파일명과 context로 남긴다.

**API 호출 설정**

| 항목 | 값 | 이유 |
|---|---|---|
| model | `${CLAUDE_MODEL:claude-opus-5-5}` | |
| max_tokens | 16000 | Opus 5.5는 사고(thinking)가 항상 켜져 있어서 사고 토큰도 이 한도에 포함된다. 원안의 2000으로는 잘릴 수 있다 **[변경]** |
| effort | `medium` (설정 가능) | Opus 5.5의 기본값이지만 명시적으로 지정한다 |
| 출력 형식 | **Structured Outputs** — `.outputConfig(ClipScriptDraft.class)` | SDK가 record에서 JSON 스키마를 만들어 형식을 강제한다. 원안의 "프롬프트로 JSON만 요청 + 파싱 실패 시 재시도"를 대체한다 **[변경]** |
| 스트리밍 | 사용하지 않음 | 출력이 짧다 |

- `ClipScriptDraft`(Claude가 채우는 부분: `title`, `scenes[]`)와 `ClipScript`(전체 `script.json`)를 분리한다. 스키마 강제는 Draft에만 건다.
- 형식은 SDK가 보장하므로 재시도는 **의미 검증 실패**(존재하지 않는 이미지 파일명, 장면 수 범위 밖 등)에만 한다. 이때 위반 내용을 메시지에 덧붙여 1회 재요청한다.
- `stop_reason` 처리: `max_tokens`이면 에러(종료 코드 3), `refusal`이면 `stop_details`를 로그로 남기고 에러.
- **[검증]** 거절(refusal)에 대비한 서버 측 fallback(`fallbacks: "default"`, beta 헤더 `server-side-fallback-2026-07-01`)을 켤지, 그리고 Java SDK의 beta 엔드포인트에서 structured output과 함께 쓸 수 있는지 M3에서 확인한다.
- 비용 기록: 응답의 `usage`(input/output 토큰)를 `workspace/{logNo}/usage.log`에 추가로 기록한다.

### 4.3 TtsService (CLOVA Voice)

```java
public interface TtsService {
    Path synthesize(String text, VoiceSpec voice, Path outFile);
}
```

- **[검증]** 엔드포인트: `POST https://naveropenapi.apigw.ntruss.com/tts-premium/v1/tts`, 헤더 `X-NCP-APIGW-API-KEY-ID`·`X-NCP-APIGW-API-KEY`, form 파라미터 `speaker, text, speed, pitch, format=mp3`. 개발 시점에 NCP 콘솔 문서로 확인한다.
- **캐시**: 파일명은 `audio/scene_01.mp3`이고, `audio/manifest.json`에 `{장면번호: sha256(speaker|speed|pitch|narration)}`을 기록한다. 해시가 같으면 다시 만들지 않는다. 사람이 장면 하나의 대사만 고치면 그 장면만 TTS를 다시 호출한다. `--force-tts`를 주면 전부 다시 만든다.
- 길이 측정은 `ffprobe -v error -show_entries format=duration -of csv=p=0 scene_01.mp3`. 장면 길이 = 음성 길이 + 꼬리 여백 0.3초.

### 4.4 VideoRenderer [변경: 3패스 구조]

원안은 장면마다 drawtext로 자막을 입혔다. 나레이션 전문 자막이 추가되면서 **drawtext는 자동 줄바꿈이 안 되는 문제**가 생기므로, 자막은 마지막에 ASS로 한 번에 입힌다.

```
패스 1 (장면별)  이미지/단색 + 줌인 + 나레이션 음성   → scenes/scene_01.mp4 ...
패스 2 (이어붙이기) concat demuxer, 재인코딩 없음     → scenes/joined.mp4
패스 3 (마감)    ASS 자막(caption+나레이션+워터마크) 입히기 + BGM 믹싱 → clip.mp4
```

**패스 1: 장면**

```bash
# 이미지 장면
ffmpeg -y -loop 1 -framerate 30 -t {dur} -i images/img_03.jpg -i audio/scene_01.mp3 \
  -filter_complex "[0:v]scale=2160:3840:force_original_aspect_ratio=increase,crop=2160:3840,\
zoompan=z='min(zoom+0.0006,1.12)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30[v];\
[1:a]apad[a]" \
  -map "[v]" -map "[a]" -t {dur} -c:v libx264 -preset veryfast -pix_fmt yuv420p \
  -c:a aac -ar 44100 -ac 2 scenes/scene_01.mp4

# image == null 장면
ffmpeg -y -f lavfi -i "color=c=#1E1E1E:s=1080x1920:r=30:d={dur}" -i audio/scene_02.mp3 ... (같은 인코딩 옵션)
```

- 2배 크기로 키운 뒤 zoompan을 적용한다(원본 크기에서 zoompan을 쓰면 떨림이 생긴다).
- `-t {dur}`과 `apad`로 길이를 영상 기준으로 고정한다(원안의 `-shortest`는 꼬리 여백을 잘라 버린다).
- **모든 장면의 코덱·해상도·fps·샘플레이트를 같게** 맞춰야 패스 2를 재인코딩 없이 할 수 있다.

**패스 2: 이어붙이기**

```bash
ffmpeg -y -f concat -safe 0 -i scenes/list.txt -c copy scenes/joined.mp4
```

**패스 3: 자막과 BGM**

```bash
ffmpeg -y -i scenes/joined.mp4 -stream_loop -1 -i bgm/calm_01.mp3 \
  -filter_complex "[0:v]subtitles=subs.ass:fontsdir=fonts[v];\
[1:a]volume=-18dB,afade=t=out:st={total-1.5}:d=1.5[b];[0:a][b]amix=inputs=2:duration=first:normalize=0[a]" \
  -map "[v]" -map "[a]" -c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -c:a aac -b:a 192k \
  -movflags +faststart clip.mp4
```

`amix`의 `normalize=0`을 빼면 나레이션 볼륨이 절반으로 줄어든다.

**ASS 자막 생성 (`AssSubtitleWriter`)**

| 스타일 | 위치 | 내용 | 표시 시간 |
|---|---|---|---|
| `Caption` | 상단 약 18%, 72pt 굵게, 흰 글자 + 검은 테두리 | 장면 caption | 장면 전체 |
| `Narration` | 하단 약 22%, 48pt, 반투명 검은 박스 | 나레이션을 문장 단위로 나눈 것 | 문장의 글자 수 비율로 장면 시간을 나눔 |
| `Watermark` | 우하단, 32pt, 불투명도 60% | `watermark` | 영상 전체 |

- 시간은 패스 1에서 측정한 장면 길이를 누적해서 계산한다. 음성이 타임라인을 결정한다는 원안의 원칙을 그대로 따른다.
- 한 줄 최대 글자 수(약 16자)를 넘으면 `\N`으로 줄을 바꾼다. 단어 경계(공백)를 우선한다.
- 텍스트의 `{`, `}`, `\`는 이스케이프한다. ASS 파일을 쓰므로 원안의 drawtext 이스케이프 문제는 없어진다.

**FfmpegRunner**

- `redirectErrorStream(true)` 후 별도 스레드에서 출력을 계속 읽는다. 마지막 200줄은 링 버퍼에 보관한다.
- 종료 코드가 0이 아니면 `FfmpegException(command, exitCode, tail)`을 던진다.
- 장면 하나당 타임아웃 120초.
- `--keep-temp`가 아니면 성공 후 `scenes/`를 지운다.

---

## 5. 설정 (`application.yml`)

```yaml
spring:
  main:
    web-application-type: none
    banner-mode: off

clipmaker:
  workspace: ./workspace
  ffmpeg-path: ffmpeg
  ffprobe-path: ffprobe
  fonts-dir: ./fonts
  font-name: "NanumSquare"          # ASS 스타일의 Fontname (fonts-dir 안의 파일)
  video: { width: 1080, height: 1920, fps: 30, background-color: "#1E1E1E" }
  bgm:
    default-file: ./bgm/default.mp3 # 필수. 없으면 render가 시작 시점에 실패
    volume-db: -18
  watermark: ""                     # 비우면 크롤링한 블로그명 사용
  claude:
    model: ${CLAUDE_MODEL:claude-opus-5-5}
    max-tokens: 16000
    effort: medium
    max-images: 15
    image-max-edge: 1024
  tts:
    provider: clova
    client-id: ${NCP_CLIENT_ID:}
    client-secret: ${NCP_CLIENT_SECRET:}
    default-speaker: nara
  crawler:
    delay-ms: 1000
    user-agent: "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ..."
    # url-templates, selectors: §4.1
```

- `ANTHROPIC_API_KEY`는 yml에 넣지 않는다. SDK의 `AnthropicOkHttpClient.fromEnv()`가 직접 읽는다.
- `.gitignore`에 `workspace/`, `bgm/`, `fonts/`, `*.mp4`를 추가한다(라이선스가 있는 리소스와 결과물은 커밋하지 않는다).

---

## 6. 패키지 구조 (원안에서 추가된 부분만)

```
com.seom.clipmaker
├── cli        RootCommand, ScriptCommand, RenderCommand, CheckCommand, ExitCodes
├── crawler    BlogCrawler, BlogUrlParser, ImageDownloader, BlogPost(record)
├── script     ScriptGenerator, PromptTemplates, ImagePreparer(축소/인코딩),
│              ScriptValidator, ScriptRepository(script.json 입출력·백업)
│   └── model  ClipScript, ClipScriptDraft, Scene, VoiceSpec, BgmSpec
├── tts        TtsService, ClovaTtsService, TtsCache(manifest)
├── video      VideoRenderer, SceneRenderer, AssSubtitleWriter, FfmpegRunner, MediaProbe
└── config     ClipMakerProperties(+ 하위 record), EnvironmentChecker
```

---

## 7. 마일스톤 (원안 수정)

| 단계 | 목표 | 완료 기준 |
|---|---|---|
| M1 | Gradle·Boot 4·picocli 골격, `check` 명령 | `java -jar clipmaker.jar check`가 점검 결과를 출력. picocli starter의 Boot 4 호환성 결론 |
| M2 | ffmpeg 단일 장면 (원안의 M4를 앞당김) | 이미지 1장 + 무음 → 9:16 mp4, 단색 배경 장면도 생성 |
| M3 | BlogCrawler | 본인 글 3개 이상에서 `post.json`과 이미지 저장. HTML fixture 테스트 |
| M4 | ScriptGenerator (vision + structured output) | 유효한 `script.json` 생성, 의미 검증 재시도 동작, `usage.log` 기록 |
| M5 | CLOVA TTS + 캐시 | 장면 하나만 수정했을 때 TTS 호출이 1회만 일어남 |
| M6 | 3패스 렌더 | 자막(caption·나레이션·워터마크)과 BGM이 들어간 `clip.mp4` |
| M7 | 마감 | 종료 코드, 에러 메시지, `--force` 백업, README |

가장 불확실한 ffmpeg(줌인 품질, libass, 한글 폰트)부터 검증하도록 순서를 바꿨다.

---

## 8. 남은 확인 사항 (구현하면서 확인)

1. picocli-spring-boot-starter가 Spring Boot 4에서 동작하는지 (M1)
2. 모바일 페이지의 실제 셀렉터, `data-lazy-src`와 `type` 파라미터 동작, pstatic의 Referer 검사 여부 (M3)
3. `og:site_name`에 블로그명이 들어 있는지 (M3)
4. Java SDK에서 이미지 블록, structured output, refusal fallback을 함께 쓰는 정확한 builder 사용법 (M4)
5. CLOVA Voice의 현재 엔드포인트, speaker 목록, 요금 (M5)
6. 사용할 ffmpeg 빌드에 libass가 포함되어 있는지 (M2)
7. 폰트·BGM의 상업적 이용 라이선스, 네이버 클립의 AI 활용 표기 정책 (업로드 전)
