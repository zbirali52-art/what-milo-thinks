# what-milo-thinks

What Milo Thinks — Upload a chat. Milo tells you what's really going on. (100% Offline Zero-LLM Chat Critic Engine)

![CI](https://github.com/zbirali52-art/what-milo-thinks/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/License-MIT-yellow.svg) ![Stack](https://img.shields.io/badge/Stack-JavaScript-blue)

## Problem & Use Case

What Milo Thinks — Upload a chat. Milo tells you what's really going on. (100% Offline Zero-LLM Chat Critic Engine) Built and maintained by `zbirali52-art` as a focused, production-oriented tool — see the architecture and original notes below for the exact workflow it serves.

## Architecture & Features

- `.env.example`
- `.github`
- `.gitignore`
- `.nojekyll`
- `LICENSE`
- `README.md`
- `index.html`

```mermaid
flowchart LR
    User[User / Operator]
    envexample[.env.example]
    github[.github]
    gitignore[.gitignore]
    nojekyll[.nojekyll]
    LICENSE[LICENSE]
    READMEmd[README.md]
    indexhtml[index.html]
    User --> envexample
    envexample --> github
    github --> gitignore
    gitignore --> nojekyll
    nojekyll --> LICENSE
    LICENSE --> READMEmd
    READMEmd --> indexhtml
```

## Tech Stack & Project Structure

- **Primary stack:** JavaScript
- **License:** MIT

```
.github/
  workflows/
    ci.yml
src/
  app/
    api
    globals.css
    layout.tsx
    page.tsx
  lib/
    chatParser.ts
  types.ts
tests/
  structure.test.mjs
.env.example
.gitignore
.nojekyll
index.html
LICENSE
next.config.mjs
package.json
README.md
tsconfig.json
```

## Quick Start

```bash
npm install
cp .env.example .env   # fill in your values; never commit .env
npm run dev
npm run start
npm run build
node --test tests/   # run the test suite
```

## Configuration

All configuration is via environment variables. Copy `.env.example` to `.env` and fill in values — real secrets are never committed.

## Roadmap / Security Notes

- Keep dependencies pinned and environment-variable driven; rotate any credential that was ever committed.
- Run the test suite and CI on every change; keep entrypoints (`index.html`, `manifest.json`, deployment configs) intact.

