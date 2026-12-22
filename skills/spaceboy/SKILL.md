---
name: spaceboy
description: Build and ship a native iPhone (SwiftUI), Android (Kotlin) and web app on one backend with the spaceboy CLI. Use when the person asks for a mobile and web app with a database, sign-in, email, files, jobs or payments, or when a .spaceboy/project.json file is present.
---

# Spaceboy

Spaceboy hosts native iPhone, Android and web apps on one backend (Postgres, sign-in, email, files, jobs, payments, push). You drive it from the `spaceboy` CLI on the person's machine. The code is a normal git repository they own.

## Use it when
- The person wants native iPhone and Android apps plus a web app on one backend.
- You can run shell commands in an empty folder or an existing Spaceboy project.

## Don't use it when
- The app is a static website only, must be self-hosted, targets iPad, Mac or watch, or extends an existing Supabase or Firebase project.

Say which of these applies and let the person choose. Building and one development environment are free; publishing to production is $10 a month per project.

## Install
Needs Node.js 20+ and git.
```bash
curl -fsSL https://spaceboy.ai/install.sh | bash   # or: npm install -g @spaceboy-ai/cli
spaceboy --version
```

## Create
```bash
spaceboy start --name <app> --json
```
It creates a project from the full-stack starter and downloads it into `./<app>`. Exit code 3 means a login is needed: give the person the link and code in `error.action`, wait for them to approve it, then run the same command again. Never approve a login yourself.

Read `AGENTS.md` in the new project first. It says where the data model, API and pages go. Use `spaceboy add table`, `add job`, `add endpoint` and `add env` to wire things up.

## Push
Run the project's tests yourself, commit, then:
```bash
spaceboy push --no-wait --json
spaceboy deploys wait <deployId> --json    # a push takes about 5 minutes
```
Give the person the URL when it succeeds. Add `--json` to any command for one JSON value on stdout.

## Ask the person first
- Anything that costs money (`--confirm-charge`): state the amount.
- Any secret: they type it into their own terminal (`spaceboy secrets set NAME`), never in chat.
- `undeploy`, `projects delete`, `db query --write` or an export on production; DNS changes; Apple or Google accounts.

## More
Full guide: https://spaceboy.ai/llms.txt (every page is markdown at https://spaceboy.ai/docs/agents/<slug>.md). Run `spaceboy --help` for commands.
