# Animation Studios Guide · ARA 5098

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5098/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5098/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Animation Studios Guide logo">

**Interactive animation studios guide with educational guidance, myths and truths and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive animation studios guide with educational guidance, myths and truths and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Teach the first drawable step, not the whole film: beginners learn by finishing one panel well, with the guide open beside the desk.
- A studio is a pipeline with people in it: name every file like a stranger must find it, review in passes, and credit the whole crew.
- Progress is information, not pressure: a slower drawing week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your pages, scenes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:50980> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (studio productions)** = `30.0`
- **Topics already covered** = `7.5`
- **Topics per week** = `1.0`
- **Weeks of study** = `10.0`

Outputs:

- **Topics left**: `22.5`
- **Needed per week**: `2.25`
- **Projected covered**: `17.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5098 demo
Animation Studios Guide
{"agent": "ara5098", "name": "Animation Studios Guide", "inputs": [30.0, 7.5, 1.0, 10.0], "result": [22.5, 2.25, 17.5, 25.0]}
$ ./bin/ara5098 calculate 30.0 7.5 1.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5098","port":50980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and protected works only in short credited excerpts, without redistribution only. Respect copyright: protected works only in short credited excerpts, without redistribution; draw and publish your own work or work you are licensed for. A studio is a pipeline with people in it: name every file like a stranger must find it, review in passes, and credit the whole crew.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (50xx · Animation, Comics & Illustration).
