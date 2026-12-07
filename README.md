# miara-bridge

A small script that sends your own device's data to Miara.

A **bridge** runs on your machine. It asks a device or service for what's new, using your own login for it, turns the answer into Miara entries (a sleep, a bottle, a diaper) and readings (room temperature, sleep stages), and sends them to your family's log. Miara keeps them as your family's data, shows them under the connection's name, and you can turn the connection off or undo everything it wrote.

This repo is the template. The part that's yours is one function, `fetch`. The rest is done: batching, retries, rate limits, idempotency, a summary of what happened.

- Python 3.10 or newer, and one dependency, `requests`. The `python3` that comes with macOS is 3.9: get a newer one with `brew install python` or [uv](https://docs.astral.sh/uv/).
- The API: <https://getmiara.com/developers> (plain-text version for agents: <https://getmiara.com/developers/llms.txt>).

## Try it in five minutes

The sandbox is a made-up family that anyone can read and write. It resets every night. You don't need an account.

```sh
git clone https://github.com/noahpresler/miara-bridge.git
cd miara-bridge
pip install -r requirements.txt

python bridge.py --sandbox --dry-run   # shows what it would send, sends nothing
python bridge.py --sandbox             # sends it
python bridge.py --sandbox             # again: nothing new, so nothing sent
```

The first real run looks like this:

```
Fetched 16 item(s) since the beginning: 5 entries, 11 readings.
Entries:  5 sent. 4 saved, 0 updated, 0 unchanged, 1 suggested, 0 skipped, 0 rejected
Readings: 11 sent, 11 new or changed
Declared metric x.sample.score
  suggested: sample:sleep-20261117: overlaps a sleep someone logged; it waits for them to answer
```

The sample data is invented by `fetch()` in `bridge.py`. It only runs against the sandbox: until you replace it, the script refuses to send to a real family.

## Make it yours

Open `bridge.py`. There are two functions to write and one list to edit.

**1. `fetch(since)`** gets what's new from your device or service and returns it as plain dicts. How depends on what you have: the service's API, an export file it gives you, a local database. Keep each item's own id.

**2. `map(items)`** turns those dicts into two lists.

- **Entries** are things that happened. `kind` is `sleep`, `bottle`, `nursing`, `diaper` or `pump`. Each needs a `source_event_id` built with `event_id()` from the service's own id, so the same item always lands on the same entry.
- **Readings** are measurements: `metric`, `started_at`, `value` (and `ended_at` for `sleep_stage`).

**3. `DECLARED_METRICS`** if your device reports something that isn't a core metric. Core metrics are `heart_rate`, `spo2`, `breathing_rate`, `room_temp_c`, `humidity`, `sound_db` and `sleep_stage`. Anything else is a metric of your own, named `x.<source>.<name>`, with a number range or 2 to 12 lowercase choices. The bridge declares it on its first run. Values are numbers or choices. Never free text.

Then set `USING_SAMPLE_DATA = False`, and test the same way as before:

```sh
python bridge.py --sandbox --dry-run
python bridge.py --sandbox
```

### Your device login

It stays on your machine. If the service gives you a session instead of taking a password every time (most do, and many rotate the refresh token on each use), save the newest one after every refresh, in a file only you can read (`chmod 600`) outside the repo, such as `~/.config/<your-bridge>/session.json`. Never keep the password itself. Put the rest in the environment your bridge runs in, for example a `.env` file next to `bridge.py`:

```
MIARA_TOKEN=miara_pat_...
MIARA_CHILD_ID=...
DEVICE_USER=...
DEVICE_PASSWORD=...
```

`.env` is in `.gitignore` (`.env.example`, with names and no values, is not). Your fetch code reads `os.environ["DEVICE_PASSWORD"]`. The bridge never sends it to Miara, and neither should your code: not in `raw`, not anywhere. Miara never asks for your device login or your Miara password.

### Your real family

1. `python bridge.py setup --name "Nursery bridge"`. It opens Miara in your browser, like `gh auth login` (over SSH or with no screen, it prints the link to open elsewhere). Sign in to Miara, check the code matches, choose the children and approve. The bridge saves its token to `.env` as `MIARA_TOKEN`, and the child's id as `MIARA_CHILD_ID` when there's one. It asks to add entries and readings; add `--read` if your code also reads the log, `--plans` if it sends a care plan, or `--monitors` if it connects a live baby monitor.
2. `python bridge.py --dry-run`, then `python bridge.py`.

Or make the token yourself: in the Miara app, Profile → AI Assistants, Apps, & Devices → New connection. Give it a name, pick the children and the scopes (`write:events` for entries, `write:observations` for readings, `write:plans` only if the bridge sends a care plan the family gave it, `write:monitors` only if it connects a baby monitor camera; the skill has the rules). The token is shown once. Put it in `.env` as `MIARA_TOKEN`, and the child's id in `MIARA_CHILD_ID` (or pass `--child`). `GET /children` lists the ids.

The connection shows in the app with the others, where anyone who can manage it can turn it off or undo everything it added.

Settings, in the environment:

| Name | What it does |
|---|---|
| `MIARA_TOKEN` | Your token. |
| `MIARA_CHILD_ID` | The child to write to. `--child` does the same. For several children, set `child_id` on each row in `map()` instead. |
| `MIARA_BASE` | The API address. Defaults to `https://getmiara.com/api/v1`. |

Flags: `--sandbox` (the public token and the sandbox's first child), `--dry-run`, `--since <time>`, `--full` (ignore the last sync and fetch everything), `--state <file>`, `--every <seconds>` (keep running; see below).

### Importing older history

When connecting a device that already has weeks or months of history, use `import` instead of stretching the live `LOOKBACK` window:

```sh
python bridge.py import --days 30 --dry-run   # compact count and date range, sends nothing
python bridge.py import --days 30             # imports last 30 days, skipping sleeps already in Miara
python bridge.py import --all                 # all available history (up to Miara's 3-year limit)
```

`import` sends `"on_overlap": "skip"` on `POST /events:batch` by default so historical sleeps that overlap ones already logged in Miara are skipped (`reason: "overlap"`) instead of queuing dozens of "Two versions" prompts on Timeline (pass `--on-overlap suggest` if you want them). Progress is saved after each 500-entry batch: if a large backfill hits the 2,000-entry daily limit, run the same command again tomorrow to pick up where it left off. `state["last_sync"]` is left untouched so ongoing live sync keeps working normally.

## Schedule it

`state.json` remembers when the last run finished and what was sent. Each run asks `fetch` for everything since a little before the last run (`LOOKBACK`, 6 hours by default), because most services finish or correct a record after the fact: a sleep gets its end, a feed its amount. Only rows that changed since they were sent go to Miara, so re-reading is cheap. Nothing breaks if a run is late or is skipped.

**How often.** For a family that checks the app during a nap, every 15 minutes feels slow. Two ways to do better:

- `python bridge.py --every 120` keeps running and syncs every 2 minutes. While it waits it holds `GET /wait` open, and Miara answers that as soon as someone in the family opens the app, so a fresh sync starts within seconds. Run it under launchd's `KeepAlive` or systemd's `Restart=always`.
- Be kind to the service you read from, especially one without an official API: check often when something is happening (a sleep is going on), and less when it's quiet.

**A sleep as it happens.** Send a sleep with `started_at` and no `ended_at` when it starts; it shows as going on. Send it again with the same `source_event_id` and an `ended_at` when it ends. If the service later gives the finished sleep its own id, keep the first id (match them by overlapping times). A second id for the same sleep comes back `suggested` against your own entry.

| Where | File |
|---|---|
| cron (Linux, macOS) | `schedule/crontab.example` |
| Keep running (`--every`) | `schedule/com.example.miara-bridge.plist` with `KeepAlive` (see the comment inside) |
| launchd (macOS) | `schedule/com.example.miara-bridge.plist` |
| systemd (Linux) | `schedule/miara-bridge.service` and `.timer` |
| GitHub Actions | `.github/workflows/bridge.yml` |

The Action is optional, and it has a cost. A bridge is meant to run where your device login already lives. On GitHub, that login has to be a repository secret, so GitHub, and anyone who can change the workflow, can use it. Keep the repo private, use a login that can only read, and limit the Miara token to one child.

## The rules

- **Every write is idempotent.** Each request carries an `Idempotency-Key` made from its content. Send the same batch again within 24 hours and Miara returns the first answer and saves nothing twice. Entries also carry your `source_event_id`: sending one again updates that entry instead of adding another. Readings are kept to the minute, one per child, metric and minute; a resend replaces it.
- **Overlaps come back `suggested` (or `skipped` during imports).** If a device's sleep overlaps one a person logged, it isn't saved twice. During live sync it waits for them to answer; if they answer or delete it, a resend comes back `skipped`. Don't work around either. During historical backfills (`import`), send `"on_overlap": "skip"` so overlapping sleeps are skipped cleanly (`reason: "overlap"`) without flooding Timeline.
- **What people change stays.** A sleep sent without `ended_at` runs as the family's timer. If someone ends it or changes its times in Miara, later sends don't move that back: the result lists it in `kept`, `send()` remembers it, and `ended_in_miara()` tells your code the sleep is over.
- **Vitals are records.** Heart rate, oxygen and breathing rate are kept and charted with real axes. Miara never interprets them, and neither should your bridge: no "normal", no "concerning", no advice.
- **Readings are numbers or choices.** The only free text is an entry's `note`: what a person typed about it in the device's own app.
- **Be gentle.** 120 requests a minute per token, 500 rows and 4 MB a request. On a 429 the bridge waits `Retry-After` and resends. On a daily limit it stops and tells you; the next run picks up where it left off. On a 5xx it backs off and tries again, up to five times.
- **Everything is the family's.** Anything you send shows in the log "via" your connection's name. They can undo all of it in one tap.

## What the summary means

| Word | Meaning |
|---|---|
| saved | New. |
| updated | You sent a change to something you sent before. |
| unchanged | Already there, same content. |
| suggested | Overlaps a sleep a person logged. Waits for them. |
| skipped | A person deleted it or answered its suggestion. Not brought back. |
| rejected | Miara refused it. The reason is printed. |

## Tests

```sh
python -m unittest discover -s tests -t .              # no network
MIARA_LIVE=1 python -m unittest tests.test_live_sandbox   # opt-in, uses the sandbox
```

## With an agent

`skills/miara-bridge/SKILL.md` is a skill that walks a coding agent through all of this: asking where your data comes from, writing `fetch` and `map`, testing on the sandbox, and scheduling.

In Claude Code:

```sh
claude plugin marketplace add noahpresler/miara-bridge
claude plugin install miara-bridge@miara
```

In another agent:

```sh
npx skills add noahpresler/miara-bridge --skill miara-bridge
```

Or paste this into your agent:

> Install the Miara bridge skill. If you're in Claude Code, run `claude plugin marketplace add noahpresler/miara-bridge`, then `claude plugin install miara-bridge@miara`. If you're in another agent, run `npx skills add noahpresler/miara-bridge --skill miara-bridge` and select your agent. Use one installation method. You can read the skill directly at https://github.com/noahpresler/miara-bridge/blob/main/skills/miara-bridge/SKILL.md (raw: https://raw.githubusercontent.com/noahpresler/miara-bridge/main/skills/miara-bridge/SKILL.md). Then use the Miara bridge skill to help me send my device's data to Miara.

## License

MIT. © 2026 Noah Presler.
