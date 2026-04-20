# Example Workflow

This is a minimal example of using the skill with pi.

## 1. Start pi in the repository

```bash
cd ~/projects/android-reverse-engineering-skill-pi
pi
```

## 2. Invoke the skill

Either ask naturally:

```text
Decompile ~/samples/app.apk and extract its API endpoints.
```

Or force-load the skill first:

```text
/skill:android-reverse-engineering
```

Then continue with:

```text
Analyze ~/samples/app.apk. Start with dependency checks, decompile it with jadx, summarize the manifest and package structure, then extract API calls.
```

## 3. Expected agent workflow

The agent should generally:

1. Run:
   ```bash
   bash scripts/check-deps.sh
   ```
2. Install missing required tools if needed:
   ```bash
   bash scripts/install-dep.sh jadx
   ```
3. Decompile:
   ```bash
   bash scripts/decompile.sh ~/samples/app.apk
   ```
4. Read the generated `AndroidManifest.xml`
5. Inspect top-level packages under `sources/`
6. Search for APIs:
   ```bash
   bash scripts/find-api-calls.sh app-decompiled/sources/
   ```
7. Summarize:
   - main activity/application class
   - likely architecture
   - discovered endpoints
   - important call chains

## 4. Common follow-up prompts

```text
Follow the call flow from LoginActivity to the network layer.
```

```text
Only show Retrofit endpoints and auth-related patterns.
```

```text
Re-run the decompilation with --engine both and compare jadx vs fernflower output.
```

## 5. Installing the package into pi

Global install:

```bash
pi install /home/amit/projects/android-reverse-engineering-skill-pi
```

Project-local install in another repo:

```bash
cd /path/to/other/project
pi install -l /home/amit/projects/android-reverse-engineering-skill-pi
```

Then start pi and use:

```text
/skill:android-reverse-engineering
```
