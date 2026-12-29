# Neighborhood Schools & Courses Guide · ARA 6069

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6069/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6069/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Neighborhood Schools & Courses Guide logo">

**Guide to public libraries and study rooms.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Guide to public libraries and study rooms. The demo is offline and deterministic: same input, same output, every time.

- Opening hours, quiet rooms, wifi and how to get a card: visit each library once and the guide answers the next neighbor in seconds.
- Hours and rules change on holidays and exam weeks: confirm with the library before a study trip.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60690> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Public libraries and study rooms to guide** = `24.0`
- **Already visited and noted** = `8.0`
- **Places added per week** = `1.0`
- **Weeks of guide building** = `10.0`

Outputs:

- **Places still to add**: `16.0`
- **Needed per week**: `1.6`
- **Projected places in guide**: `18.0`
- **Guide progress (%)**: `33.33`

```console
$ ./bin/ara6069 demo
Neighborhood Schools & Courses Guide
{"agent": "ara6069", "name": "Neighborhood Schools & Courses Guide", "inputs": [24.0, 8.0, 1.0, 10.0], "result": [16.0, 1.6, 18.0, 33.33]}
$ ./bin/ara6069 calculate 24.0 8.0 1.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6069","port":60690}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Confirm schedules, enrollment rules and transport details with the school itself. Hours and rules change on holidays and exam weeks: confirm with the library before a study trip.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
