# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

This is a freshly generated IntelliJ IDEA Java project with no application code yet. `src/Main.java` is the IDE's "Hello" template. There is no build tool (no Maven/Gradle), no dependencies, and no tests.

- **JDK 25** (`.idea/misc.xml` sets `languageLevel="JDK_25"`). `Main.java` uses Java 25 compact source files: a top-level `void main()` with no enclosing class, and `IO.println`. Don't "fix" these into the classic `public class Main { public static void main(String[] args) }` form unless asked.
- The source root is `src/` (see `clip-project.iml`). IntelliJ compiles into `out/`, which is gitignored.
- Planned app: ClipMaker (Naver blog post → 9:16 clip video), a Spring Boot 4 + picocli CLI on Gradle. The original design is in `.claude/design/blog-to-clip-design.md`, and the confirmed decisions are in `.claude/design/blog-to-clip-spec.md`. Where the two differ, follow the spec.
- `untitled/.idea/workspace.xml` is a leftover from a stray IntelliJ project. It isn't part of the build.

## Commands

Without a build tool, use the JDK directly:

```sh
# Run a single-file program directly (source-launcher mode)
java src/Main.java

# Compile into out/ (matches IntelliJ's output dir) and run
javac -d out src/*.java
java -cp out Main
```

If you add Maven or Gradle, or a test framework, update this file with the build and test commands.
