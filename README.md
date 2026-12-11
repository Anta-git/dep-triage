# dep-triage

A dependency vulnerability triage assistant. Point it at a project's `pom.xml` or `package.json`.
It finds known vulnerabilities in the dependencies, explains which ones actually matter for that
project, and suggests the safest upgrade.

Status: in development.

## How it works

1. Parse the dependency file into a list of packages and versions.
2. Look up each package in the [OSV.dev](https://osv.dev) vulnerability database.
3. An LLM explains each vulnerability's real risk in context and suggests an upgrade.
4. An evaluation set of known cases measures how often that advice is right.

## Stack

- Backend: Java 21, Spring Boot 4.2, Maven
- Frontend: React 19, TypeScript, Vite
- Vulnerability data: OSV.dev API

## Run it locally

You need JDK 21 and Node 24.

Start the backend on port 8080:

```bash
cd backend
./mvnw spring-boot:run      # Windows PowerShell: .\mvnw.cmd spring-boot:run
```

In a second terminal, start the frontend on port 5173:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. In development, the frontend forwards requests under `/api` and
`/actuator` to the backend. To check the backend alone, open http://localhost:8080/actuator/health,
which returns `{"status":"UP"}`.

## Tests

```bash
cd backend && ./mvnw test
cd frontend && npm run build && npm run lint
```

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| 1 | Project setup: Spring Boot backend, React frontend, dev proxy | Done |
| 2 | Parse `pom.xml` and `package.json`, look up vulnerabilities in OSV.dev, list them in the UI | Next |
| 3 | LLM explanations and upgrade suggestions, structured output, caching | |
| 4 | Evaluation set, tests, CI, deployment | |
