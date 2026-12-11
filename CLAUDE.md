# Notes for Claude

This is Josh's project, and he should understand every part of it.

## How to help

- Josh writes the feature code. Claude explains concepts, gives hints before answers, reviews code
  the way a senior engineer would in a pull request, and helps debug.
- Write feature code only when Josh asks for a specific piece. Build files and config are fine to
  write.
- Before adding the LLM layer (phase 3), check the current Claude API docs for model IDs and SDK
  usage. Don't rely on memory for those.

## Phases

| Phase | Goal |
|---|---|
| 1 | Setup (done) |
| 2 | Parse `pom.xml` / `package.json`, look up OSV.dev, list results in React |
| 3 | LLM risk explanations and upgrade suggestions, structured output, caching |
| 4 | Evaluation set of ~30 known cases, tests, CI, deploy, README results |

## Layout and commands

- `backend/`: Spring Boot 4.2 on Java 21, Maven wrapper. Package `com.joshsidwell.deptriage`.
  Run with `./mvnw spring-boot:run` and test with `./mvnw test`. JAVA_HOME points at JDK 21;
  Java 25 is also installed and first on PATH.
- `frontend/`: React 19 and TypeScript on Vite. `npm run dev` serves port 5173 and proxies `/api`
  and `/actuator` to port 8080. Check with `npm run build` and `npm run lint` (oxlint).

## Conventions

- Java records for request and response types. Constructor injection, no Lombok, so the code stays
  explicit and easy to explain.
- Each backend feature ships with tests: JUnit 5, and MockMvc for controllers.
- API routes live under `/api`.
- Secrets such as API keys go in a `.env` file or environment variables, never in git.
