# FocusFrame

A local Python app that decides **when** to show you a notification. It watches your webcam for your emotional state, checks which app you're using and what your calendar says, then delivers, defers or batches each notification so you aren't interrupted while you're focused or frustrated.

Everything runs on your own machine. Webcam frames are processed locally and are not uploaded anywhere.

> Status: working local MVP (Windows is the best-supported platform).

## How it works

1. **Notifications come in** from one or more sources: a demo generator, a JSONL file, a drop-folder of JSON files, or an IMAP mailbox.
2. **Context is gathered**: your current emotion (FER, or an ONNX model), the foreground app and its category (focus or casual), configured time blocks, and optionally Google Calendar events.
3. **A rule engine decides** what to do with each notification: deliver now, defer for N minutes, or hold it for the next batch.
4. **A scheduler releases** deferred items when their time is up, and batches low-priority ones on an interval (25 minutes by default).
5. **Everything is logged** to a local SQLite database, so you can review it in the dashboard or export a report.

### Default rules

| Rule | Action |
| --- | --- |
| Negative emotion (angry, fear, disgust) in a focus app | Defer |
| Sadness | Short defer |
| Relaxed emotion in a focus context | Batch |
| Casual apps | Deliver |
| Anything else | Deliver |

Rules are stored in the database and have priorities, so you can change or add your own.

## Features

- Emotion-aware delivery using a webcam (`fer`, or ONNX Runtime)
- Foreground app tracking (uses `pywin32` on Windows; best-effort fallback on Linux and macOS)
- Calendar-aware: time blocks in `config.yaml` plus optional Google Calendar integration
- Editable rule engine, with a command-line tool to list, update, export, import and reset rules
- Tkinter dashboard with a live feed, analytics and report export (CSV or JSON)
- Optional feedback prompt, so you can mark a decision as right or wrong
- Plugin hook: a plugin exposes `on_decision(note, state)`

## Quick start

Requires Python 3.10 or newer and a webcam.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

# Demo mode: generates a test notification every 30 seconds
python -m focusframe.main --demo
```

Options:

| Flag | Meaning |
| --- | --- |
| `--demo` | Use the demo notification source |
| `--camera N` | Camera index (default `0`) |
| `--config PATH` | Config file (default `config.yaml`) |

## Configuration

Everything is set in [`config.yaml`](config.yaml): the emotion backend, sampling intervals, notification sources, time blocks, app categories, batching and feedback.

To read from an email inbox, enable the `imap` source and supply your own credentials. Use an app password, and don't commit it.

## Managing rules

```bash
python tools/rules_cli.py list
python tools/rules_cli.py update <rule_id> --action defer --minutes 20
python tools/rules_cli.py export rules.json
python tools/rules_cli.py import rules.json
python tools/rules_cli.py reset
```

## Google Calendar (optional)

See [GOOGLE_CALENDAR_SETUP.md](GOOGLE_CALENDAR_SETUP.md). Without it, FocusFrame uses only the time blocks in `config.yaml`.

## More docs

- [PREMIUM_FEATURES.md](PREMIUM_FEATURES.md): dashboard and calendar enhancements
- [plugins/README.md](plugins/README.md): writing a plugin
- [reports/README.md](reports/README.md): analytics and reports

## Project layout

```
focusframe/     core package (main loop, rules, scheduler, context, dashboard, storage)
tools/          rules_cli.py
plugins/        plugin examples and profiles
reports/        analytics and reporting scripts
config.yaml     runtime configuration
```

## Roadmap

- Desktop packaging and tray controls
- Onboarding and profile selector
- Plugin and integration examples

## Privacy

FocusFrame reads your webcam, your foreground app names and your calendar. All of that stays on your machine. Delete `focusframe.db` at any time to clear what it has logged.
