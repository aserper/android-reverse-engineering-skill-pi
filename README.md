# Android Reverse Engineering Skill for pi

This project adapts Simone Avogadro's [`android-reverse-engineering-skill`](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) so it works cleanly with **pi** instead of Claude Code.

It is both:
- a project-local pi skill repository
- an installable pi package via `pi install`

## What changed

- Converted the skill to pi's project-local skill layout:

```text
.pi/skills/android-reverse-engineering/
```

- Rewrote `SKILL.md` frontmatter to match pi's skill format (`name` + `description`)
- Removed Claude-specific plugin structure, slash-command docs, and `${CLAUDE_PLUGIN_ROOT}` references
- Kept the original helper scripts and reference guides
- Updated the skill instructions to use paths relative to the skill directory

## Project structure

```text
android-reverse-engineering-skill-pi/
├── .pi/
│   └── skills/
│       └── android-reverse-engineering/
│           ├── SKILL.md
│           ├── references/
│           └── scripts/
├── LICENSE
└── README.md
```

## Using it with pi

### Option 1: use it directly from this repository

If you start pi inside this repository, the skill should be auto-discovered from:

```text
.pi/skills/android-reverse-engineering/
```

Example:

```bash
cd ~/projects/android-reverse-engineering-skill-pi
pi
```

Then ask naturally, for example:

- `Decompile this APK`
- `Reverse engineer this Android app`
- `Extract API endpoints from this APK`
- `Follow the call flow from LoginActivity`

Or invoke it directly:

```text
/skill:android-reverse-engineering
```

### Option 2: install it as a reusable pi package

Global install:

```bash
pi install /home/amit/projects/android-reverse-engineering-skill-pi
```

Project-local install into another repo:

```bash
pi install -l /home/amit/projects/android-reverse-engineering-skill-pi
```

This repository includes a `package.json` with a `pi.skills` entry pointing at `./.pi/skills`, so pi can load it as a package source.

## Helper scripts

From the skill directory:

```bash
cd ~/projects/android-reverse-engineering-skill-pi/.pi/skills/android-reverse-engineering
bash scripts/check-deps.sh
bash scripts/install-dep.sh jadx
bash scripts/decompile.sh app.apk
bash scripts/find-api-calls.sh output/sources/
```

## Requirements

Required:
- Java JDK 17+
- `jadx`

Optional but recommended:
- Vineflower/Fernflower
- `dex2jar`
- `apktool`
- `adb`

See:
- `.pi/skills/android-reverse-engineering/references/setup-guide.md`

## Example

See:
- `examples/example-workflow.md`

## Attribution

Original project by Simone Avogadro:
- https://github.com/SimoneAvogadro/android-reverse-engineering-skill

This repository is an adaptation for pi skill loading and usage.
