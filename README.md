<p align="center"><img src="priv/static/images/asler-mark.svg" width="120" alt="Asler paper koi logo" /></p>

# Asler

[![CLA assistant](https://cla-assistant.io/readme/badge/typster-io/asler)](https://cla-assistant.io/typster-io/asler)
[![CI](https://github.com/typster-io/asler/actions/workflows/ci.yml/badge.svg)](https://github.com/typster-io/asler/actions/workflows/ci.yml)
[![Elixir](https://img.shields.io/badge/elixir-%3E%3D1.19-4B275F?logo=elixir)](https://elixir-lang.org)
[![Erlang/OTP](https://img.shields.io/badge/erlang%2FOTP-%3E%3D28-A90533?logo=erlang)](https://www.erlang.org)
[![Bun](https://img.shields.io/badge/bun-%3E%3D1.3-fbf0df?logo=bun)](https://bun.sh)
[![Conventional Commits](https://img.shields.io/badge/commits-conventional-FE5196?logo=conventionalcommits)](https://www.conventionalcommits.org)
[![License: Asler NC-SA 1.0](https://img.shields.io/badge/license-Asler%20NC--SA%201.0-blue)](./LICENSE)
[![Pixi](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/prefix-dev/pixi/main/assets/badge/v0.json)](https://pixi.sh)
[![Dev Containers](https://img.shields.io/badge/dev_containers-supported-0078D4?logo=docker)](https://containers.dev)
[![Phoenix LiveView](https://img.shields.io/badge/Phoenix_LiveView-1.1.34-FD4F00?logo=phoenixframework)](https://hexdocs.pm/phoenix_live_view)

**The [Typst](https://typst.app) editor for writing that ships.**

Typst is a modern LaTeX alternative — a markup-based language for producing beautiful, structured documents. Asler is the browser IDE around it: a polished three-pane editor (files · source · live preview) with cloud projects, auto-save, keyboard-first UX, and zero install. Write Typst, compile to PDF in ~200 ms, share a link.

## Screenshots

**Editor** · [Full-size light](docs/screenshots/editor-light.webp) · [Full-size dark](docs/screenshots/editor-dark.webp)

<img src="docs/screenshots/editor.webp" width="3248" height="2112" alt="Typst source beside the compiled coastal field notes in the Asler editor">

**Projects** · [Full-size light](docs/screenshots/projects-light.webp) · [Full-size dark](docs/screenshots/projects-dark.webp)

<img src="docs/screenshots/projects.webp" width="3248" height="2112" loading="lazy" alt="Asler dashboard listing four writing projects">

**Homepage** · [Full-size light](docs/screenshots/home-light.webp) · [Full-size dark](docs/screenshots/home-dark.webp)

<img src="docs/screenshots/home.webp" width="3248" height="2112" loading="lazy" alt="Asler homepage with a preview of the Typst editor">

**Registration** · [Full-size light](docs/screenshots/registration-light.webp) · [Full-size dark](docs/screenshots/registration-dark.webp)

<img src="docs/screenshots/registration.webp" width="3248" height="2112" loading="lazy" alt="Asler email registration form">

---

## Stack

| Layer | Technology |
|---|---|
| Backend | Elixir 1.19 + Phoenix 1.8 + LiveView 1.1 on BEAM (Erlang/OTP 28) |
| Frontend | Bun 1.3 · Tailwind CSS · salad_ui components |
| Database | PostgreSQL 19 (Ecto) |
| Object storage | RustFS (S3-compatible) |
| Background jobs | Oban 2.24 |
| Testing | ExUnit · Playwright (browser E2E) |
| Dev environment | Pixi · prek · Docker Compose |

---

## Quick start

The fastest way to run Asler is with Docker. Everything runs in containers — no toolchain setup needed.

```bash
docker compose up
```

Open [http://localhost:4000](http://localhost:4000)

That's it. Docker Compose starts PostgreSQL, RustFS, and the app together. The app container waits for both services to be healthy before booting

> Looking to set up a local dev environment, use Pixi, or work inside a Dev Container? See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Running tests

```bash
mix test                        # Elixir unit tests
cd assets && bun run test:e2e   # Browser E2E tests (Playwright)
```

---

## Roadmap

**`codemirror-lang-typst` — a proper Lezer grammar (planned, standalone npm package).**
Typst syntax highlighting in the editor is currently powered by [Shiki](https://shiki.style)'s
official Typst TextMate grammar, painted as CodeMirror decorations
(`assets/js/typst_highlight.js`). That gives VS Code-quality colors today, but it is
*highlighting only* — there is no real grammar, so we don't get structural features
(code folding, indentation, bracket matching, structure-aware selection, incremental
parsing). The ecosystem currently has **no** CodeMirror 6 Lezer grammar for Typst.

The plan is to author one as its own repo/npm package (`codemirror-lang-typst`) and consume
it here, swapping it in behind the existing `typst()` entry point. It's a sizeable effort —
Typst interleaves markup, `#` code, and `$ $` math modes plus content blocks, so the grammar
needs external tokenizers/nesting. [`frozolotl/tree-sitter-typst`](https://github.com/frozolotl/tree-sitter-typst)
(correctness-focused) is a useful reference, though Lezer's tree-sitter importer handles
complex grammars poorly, so it'd be largely from scratch.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide — dev workflow, code style, commit conventions, and design system reference

**Quick checklist before opening a PR:**

- prek runs automatically on commit (pre-commit hooks). Fix any failures before pushing
- Run `mix precommit` manually to catch compile warnings, unused deps, formatting, and test failures
- Follow [Conventional Commits](https://www.conventionalcommits.org) (TODO —  enforced on `main` by GitHub rulesets)
- Keep CSS changes consistent with the `--mk-*` design tokens in `assets/css/app.css`
