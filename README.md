# daily-log

A plain Markdown daily log, kept in `daily-log.md`. A GitHub Actions workflow adds each day's entries automatically, so the log grows without manual editing.

## What it contains

- `daily-log.md` — the log. It starts with `# Daily Log`, followed by one line per entry in the format `- YYYY-MM-DD Daily log entry N`, for example `- 2026-11-12 Daily log entry 1`. Three early lines predate that format: unnumbered lines dated 2026-10-25 and 2026-10-26, and a `- 2026-10-27` manual web test entry line.
- `DAILY_LOG.md` — a separate, short log of manual daily check-ins. It is not updated by the workflow; its entries so far are two check-ins dated 2026-11-24.
- `.github/workflows/daily-log.yml` — the automation that adds entries.
- `LICENSE` — MIT License.

## How it works

The `Daily Log` workflow runs every day at 17:00 UTC. It takes the date in the `Asia/Yangon` timezone and, starting the day after the first numbered entry (2026-10-26), checks each day through today. For a day with no numbered entry yet, it writes entries 1 through 10 — each as a separate commit, with messages such as `Daily log 2026-11-12 entry 1` — and pushes to `main`; a day that already has any numbered entry is left as is, so a partial day is not completed. Days the scheduled run missed (for example when it is delayed past midnight) are backfilled on the next run, in chronological order. If every day through today already has entries, the run does nothing.

## Why ten entries a day

Each entry is its own commit, so a complete day adds ten commits. The workflow file notes the idea behind that: 10 commits a day makes a darker square on the contribution graph, so the daily log also keeps the habit visible.

## How to use it

- To read the log, open `daily-log.md`.
- To add a day's entries on demand, go to Actions > Daily Log > Run workflow.
- To add an entry by hand, append a line to `daily-log.md` in the same format and commit it.
- To change the schedule or the number of entries, edit `.github/workflows/daily-log.yml`.

## Scope

There is nothing to install, build, or run locally: this repository has no application code, dependencies, or tests. The entries are short placeholder lines with a date and a number; they do not contain journal text.

## License

MIT — see `LICENSE`.
