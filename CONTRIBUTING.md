# Contributing to AirWindow BD

Thanks for taking the time to help. Bug reports, fixes, docs and ideas are all welcome.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
- Check the [open issues](https://github.com/jahin-7/airwindow-bd/issues) so you don't duplicate work.
- Found a security problem? Don't open a public issue. Email jahinrashid7@gmail.com instead.

## Setting up

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cd apps/web && npm install
```

The full run order (data build, API, web, Android) is in the README under **Run it**.

## Making a change

1. Fork the repo and create a branch from `main` (for example `fix/short-description`).
2. Keep each PR to one change. Small PRs get reviewed faster.
3. Write commit messages that say what changed and why, in plain words.
4. Update the README or docs if behaviour changes.

## Checks

Run these before opening a PR:

```bash
.venv/bin/python -m pytest tests -q
cd apps/web && npm test
```

If you touched the Android app, also make sure it builds: `cd apps/android && ./gradlew assembleDebug`.

## Project rules

- **2024 is the test year.** Never use it for training, feature choice or picking a model variant. Validation is 2023. If a change touches the data pipeline, say in the PR how you kept 2024 out.
- If a change moves any number in the Results tables, update the README in the same PR and explain why it moved.
- Don't commit raw data (`data/raw/`) or anything from `services/api/.env`. Use the OpenAQ key locally only.

## Pull requests

Fill in the PR template, link the issue it closes (`Closes #12`), and add screenshots for anything visual. I'll review as soon as I can and may ask for changes. That's normal, not a rejection.

By contributing you agree that your work is released under this repository's licence, and that you'll follow the [Code of Conduct](CODE_OF_CONDUCT.md).
