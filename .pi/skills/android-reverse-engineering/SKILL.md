---
name: android-reverse-engineering
description: Decompile Android APK, XAPK, JAR, and AAR files using jadx or Fernflower/Vineflower. Reverse engineer Android apps, extract HTTP API endpoints such as Retrofit and OkHttp calls, and trace call flows from UI to network code. Use when the user wants to decompile, analyze, or reverse engineer Android packages, find API endpoints, or follow call flows.
---

# Android Reverse Engineering

Decompile Android APK, XAPK, JAR, and AAR files using jadx and Fernflower/Vineflower, trace call flows through application code and libraries, and produce structured documentation of extracted APIs. Two decompiler engines are supported: jadx for broad Android coverage and Fernflower/Vineflower for higher-quality output on complex Java code. They can also be used together for comparison.

## Prerequisites

This skill requires **Java JDK 17+** and **jadx** to be installed. **Fernflower/Vineflower** and **dex2jar** are optional but recommended for better decompilation quality.

Run the dependency checker:

```bash
bash scripts/check-deps.sh
```

If anything is missing, follow `references/setup-guide.md` or run the installer helper:

```bash
bash scripts/install-dep.sh <dep>
```

## Workflow

### Phase 1: Verify dependencies

Run:

```bash
bash scripts/check-deps.sh
```

The output contains machine-readable lines:
- `INSTALL_REQUIRED:<dep>` — required before proceeding
- `INSTALL_OPTIONAL:<dep>` — recommended but not blocking

If required dependencies are missing, install them:

```bash
bash scripts/install-dep.sh <dep>
```

If optional dependencies are missing, ask the user whether they want them installed. Recommend Vineflower and dex2jar for better results.

After installation, re-run `check-deps.sh` and do not continue until all required dependencies are available.

### Phase 2: Decompile

Choose an engine and run:

```bash
bash scripts/decompile.sh [OPTIONS] <file>
```

Supported input formats: APK, XAPK, JAR, AAR.

Options:
- `-o <dir>` — custom output directory
- `--deobf` — enable deobfuscation
- `--no-res` — skip resources for faster code-only output
- `--engine ENGINE` — `jadx`, `fernflower`, or `both`

Engine strategy:

| Situation | Engine |
|---|---|
| First pass on any APK | `jadx` |
| JAR/AAR analysis | `fernflower` |
| jadx output has warnings or broken code | `both` |
| Complex lambdas/generics/streams | `fernflower` |
| Fast overview of a large APK | `jadx --no-res` |

For XAPK files, the script automatically extracts the archive, finds embedded APKs, and decompiles each one into a separate subdirectory.

See `references/jadx-usage.md` and `references/fernflower-usage.md` for more detail.

### Phase 3: Analyze structure

After decompilation:

1. Read `AndroidManifest.xml` from `<output>/resources/AndroidManifest.xml`
2. Identify the main launcher Activity, Services, Receivers, Providers, permissions, and Application class
3. Survey packages under `<output>/sources/`
4. Identify architecture patterns like MVP, MVVM, or Clean Architecture
5. Note likely network-related packages such as `api`, `network`, `repository`, `service`, `retrofit`, and `http`

### Phase 4: Trace call flows

Follow execution from UI entry points down to HTTP calls:

1. Start at the main Activity or Application class
2. Read initialization paths such as `Application.onCreate()`
3. Trace click listeners and handlers into ViewModels, Presenters, Repositories, and API services
4. If Dagger/Hilt is used, inspect modules and bindings
5. In obfuscated apps, anchor on string literals, URLs, and Retrofit annotations

See `references/call-flow-analysis.md`.

### Phase 5: Extract and document APIs

Run a broad search:

```bash
bash scripts/find-api-calls.sh <output>/sources/
```

Targeted searches:

```bash
bash scripts/find-api-calls.sh <output>/sources/ --retrofit
bash scripts/find-api-calls.sh <output>/sources/ --urls
bash scripts/find-api-calls.sh <output>/sources/ --auth
```

For each endpoint, document:
- HTTP method and path
- Base URL
- Path/query parameters
- Headers and authentication
- Request body
- Response type
- Calling chain from UI to network

Use this template:

```markdown
### `METHOD /path`

- **Source**: `com.example.api.ApiService` (ApiService.java:42)
- **Base URL**: `https://api.example.com/v1`
- **Path params**: `id` (String)
- **Query params**: `page` (int), `limit` (int)
- **Headers**: `Authorization: Bearer <token>`
- **Request body**: `{ "email": "string", "password": "string" }`
- **Response**: `ApiResponse<User>`
- **Called from**: `LoginActivity → LoginViewModel → UserRepository → ApiService`
```

See `references/api-extraction-patterns.md`.

## Output

At the end of the workflow, deliver:

1. Decompiled source in the output directory
2. Architecture summary
3. API documentation for discovered endpoints
4. Call flow maps for important features such as authentication

## Notes for pi

- Pi loads this skill from `.pi/skills/android-reverse-engineering/`
- Use `read` to inspect reference markdown files when needed
- Use `bash` from this skill directory or reference files with paths relative to this skill directory
- The skill is also invocable with `/skill:android-reverse-engineering`
