---
name: miara-bridge
description: Build a bridge that sends a person's own device or service data (sleep, feeds, diapers, pumps, room readings, vitals, care plans, and live baby monitor video/snapshots) to their Miara log. Use when someone wants data or live camera video from a baby monitor, tracker, sensor or export file in Miara, or asks to write, test or schedule a Miara bridge.
---

# Build a Miara bridge

You are helping someone send their own data to their family's Miara log with the `miara-bridge` template. If the current folder isn't a copy of it (no `bridge.py` with `fetch` and `map`), clone https://github.com/noahpresler/miara-bridge into a new folder and work there. The template already does batching, retries, rate limits, idempotency keys and the summary. Your job is two functions, `fetch` and `map`, plus testing and scheduling.

Reference: https://getmiara.com/developers/llms.txt (short) and https://getmiara.com/api/v1/openapi.json (full).

## Rules. Never break these.

1. **Never interpret vitals.** Heart rate, oxygen and breathing rate are records. Don't label them normal, high, low or concerning, don't suggest what to do, and don't build alerts from them.
2. **Free text only as a person's note.** Readings are numbers or one of a fixed set of lowercase choices. An entry may carry a `note`, but only what a person typed about that entry in the device's own app, as they wrote it. Never write notes yourself, and never fill one with device messages, errors, ids, or who logged it.
3. **Never ask for the person's Miara password, and never ask them to paste a token.** `setup` connects by having them sign in to Miara in their browser. The token never passes through the chat.
4. **The device login stays local.** It lives only in the person's own environment (a `.env` that is in `.gitignore`, or their system's secret store). Never put it in the repo, in `raw`, in a log, or in any request to Miara. Never print it.
5. **Use the sandbox until the person says go.** Don't send anything real before the sandbox run looks right, and never send real data to the sandbox.
6. **Don't work around `suggested` or `skipped`.** Those are people's answers.

## Steps

### 1. Find out what they have

Ask, one thing at a time:
- Which device or service is it, and which child is it for?
- How does its data come out? An official export (a file or a download), an API they can log in to, or a file or database on their own machine? Prefer the official way over anything that imitates the app.
- What does it record? Sleeps, feeds, diapers, pumps (entries), room temperature, humidity, sound, sleep stages, heart rate, oxygen, breathing (readings), live camera video or snapshots (baby monitor), or something else?
- Does the device or service hold past history they want to bring in when connecting (days, weeks or months of older sleeps and logs), and have they already been logging in Miara?
- Where will it run? Their own computer or a small always-on machine is the default. GitHub Actions is possible but puts the device login in GitHub secrets; say so.

Then look at what the service really returns before writing `map`. Add a `probe` command that signs in and prints, without personal data, which calls answer, how many items each returns, and the keys and types they have — including checking how far back the service's history endpoint answers and whether it caps per-request ranges or subscription retention. Documented or remembered endpoints are often wrong: one may answer 404 or 422 while another holds the data, and one may take a count where you expected a time range. If everything comes back empty, ask whether the device has been used lately before changing code.

### 2. Write `fetch(since)`

In `bridge.py`. Return what's new since `since` (a UTC datetime, `None` on the first run) as plain dicts, each with the service's own id. Read the device login from `os.environ`, and add the variable names to `.env.example` (names only, no values). If the service hands back a session (access and refresh tokens), store that instead of the password: a file outside the repo with mode 600, rewritten after every refresh, because many services rotate the refresh token and the old one stops working.

Bring in everything the service has that Miara can hold, not just the sensor data: diapers, bottles, nursing and pumps that people log in the device's own app are entries too. Fetch a window, not just what's new: `since` already reaches back `LOOKBACK` (6 hours) before the last run, because services finish and correct records after the fact. Unchanged rows aren't resent, so don't filter them yourself. If the service has no official API, say so to the person, point at where the calls were documented, and keep requests few: no polling faster than the data changes. If the person pastes a password or token into the chat, tell them to put it in `.env` and not to share it again. Handle the service's paging and its own errors; if it fails, raise an exception with a plain message (the bridge prints it and doesn't move the last sync time).

### 3. Write `map(items)`

Turn items into entries and readings.

- **Entries**: kinds `sleep`, `bottle`, `nursing`, `diaper`, `pump` only. `source_event_id` always from `event_id(<the service's own id>)`, never from the run time, a counter or a hash of the content. Details follow the API: bottle `volume_ml` and `contents` (`breast_milk`, `formula`, `mixed`); nursing `left_seconds`, `right_seconds`; diaper `diaper` (`wet`, `dirty`, `mixed`, `dry`); pump `total_ml` or `duration_seconds`; sleep `{}` with `started_at` and `ended_at`, or without `ended_at` while it's going on (send it again with the same `source_event_id` once it ends; if the service then gives the finished sleep a new id, keep the first one by matching overlapping times). Convert units yourself. Times are ISO 8601 with an offset; `iso()` does it.
- **Readings**: first look at `GET /metrics`. If a **core** metric fits (`heart_rate`, `spo2`, `breathing_rate`, `room_temp_c`, `humidity`, `sound_db`, `sleep_stage`), use it exactly, in its unit and range. Otherwise declare an `x.<source>.<metric>` in `DECLARED_METRICS`: lowercase letters, digits and underscores, a short plain label, and either `min`/`max`/`unit` for a number or 2 to 12 lowercase `choices`. Never a text field. If the device's score or label can't be a number or a fixed choice, leave it out.
- **Notes**: if the service has a comment a person typed on that record, send it as the entry's `note` (up to 2,000 characters). If it has none, leave `note` out rather than sending it empty: an entry sent without `note` keeps the one someone added in Miara.
- **Sleeps the device splits**: many devices end a sleep at every brief wake. Join pieces less than a few minutes apart into one sleep, and keep the first piece's id.
- **A sleep still going**: if the service has both a history that saves each piece of a sleep as it closes and a live feed (fell asleep, woke up), a sleep that stirred and went on looks finished in the history at its first stir. Let the feed decide: a sleep the feed has open stays open over the history's newest piece until the feed's wake. Over an older piece it doesn't: a later sleep in the history means the device missed the wake, so take the history's end. Test both.
- **What people change stays**: an open sleep runs as the family's timer, and someone may end it, or change its start or wakes, in Miara. Later sends don't move that back. `send()` records it from the result's `kept`; before counting a sleep as still going (a live screen, a loop that waits for the end), check `ended_in_miara(state, source_event_id)`. A result with `joined` means the sleep merged into a timer someone started; your `ended_at` still ends it.
- Leave out anything you can't map cleanly, but don't drop it silently: count what wasn't read by type and show it in the dry run, so the person can ask for it. Print nothing about it that includes personal data. Never put media links (video, photo or clip URLs) in `raw`, and leave who logged it (names, relations) and the note out of `raw`.
- **Several children**: set `child_id` on each row from a mapping the person configures (service id to Miara child id). Never guess, and skip a child that isn't mapped.

Set `SOURCE` to a short lowercase name for this bridge, update the stub's `x.sample.score` declaration or delete it, and set `USING_SAMPLE_DATA = False`.

### 4. Test on the sandbox

```sh
python bridge.py --sandbox --dry-run   # check the printed entries and readings by eye
python bridge.py --sandbox             # sends to the made-up family
python bridge.py --sandbox             # should send nothing new
python -m unittest discover -s tests -t .
```

Read the summary with the person. `saved` and `unchanged` are good. `suggested` means a sleep overlapped one that was already there. `rejected` prints a reason; fix `map` and run again. The sandbox is shared and limited to 30 requests a minute across everyone, so don't loop.

Add a unit test for `map` with a couple of real-shaped sample items (with names and values changed or made up).

### 5. Connect to their family

Only when the sandbox run is right. Give the person one command to run themselves, in their own terminal: an `install.sh` that does everything, in order, and can be run again safely (it keeps what's done and asks before changing it):

1. **Get Python ready.** Find Python 3.10 or newer; if the computer has none that works, offer to install `uv` and use it. Make `.venv` and install `requirements.txt`. No manual `pip` or `venv` steps for the person.
2. **Sign in to the device**, asking for the email, password and any code it sends, in the terminal. Ask for a wrong password again; don't exit. Keep the session, not the password.
3. **Connect to Miara**: `python bridge.py setup --name "<device> bridge"` (add `--read` only if your code reads the log, `--plans` only if it sends a care plan, `--monitors` only if it connects a baby monitor camera; see below). It opens Miara in their browser (or prints the link and code when no browser can open, e.g. over SSH); they sign in, check the code matches the terminal, choose the children and approve. The page tells them to go back to the terminal, and the bridge picks up the token by itself and saves `MIARA_TOKEN` to `.env` (mode 600).
4. **Match the children.** Match the device's babies to Miara's children by first name and confirm each match; otherwise let them pick from a numbered list. Save the mapping to `.env`.
5. **Show, then ask — and offer history import.** Do a dry run against their family and show what will be added, in words ("2 sleeps, 1 diaper"), then ask before sending. Nothing goes on no. If the device holds older history (more than the live lookback window), ask whether they want to import past history too (e.g. last 7 days, last 30 days, or all available) — show a compact count and date range first, confirm, and keep a standalone `python bridge.py import` command so they can import or backfill later without re-running setup. See **Importing history on connection** below.
6. **Offer to keep it running** (step 6).

Load `.env` automatically (without overriding what's already set) and keep state next to the script, so every command works from any folder. Error messages say which command to run next (`Run: ./install.sh`). Add `status` (running or not, last sync, what's left to fix, the log's last lines) and `stop`. Don't run any of it for the person and don't ask for the token.

If the browser sign-in can't work for them, the fallback is the app: **Profile → Siri, assistants and connections → New connection**, allowing it to add entries and add readings, then the token into `.env` as `MIARA_TOKEN`.

Then `python bridge.py --dry-run` and `python bridge.py` against their real family, and check the log in the app shows the entries under the connection's name.

### 6. Schedule it

On a Mac, have setup install and load a LaunchAgent itself (`launchctl bootstrap gui/$UID`, `KeepAlive`, logs next to the script) rather than asking the person to copy a plist. A LaunchAgent runs only while they're logged in, so on an always-on Mac check and tell them, in the System Settings words, what's missing: **Energy → Prevent automatic sleeping when the display is off** (`pmset -g custom` shows AC `sleep`), **Start up automatically after a power failure** (`autorestart`), and **Users & Groups → Automatically log in as** (`defaults read /Library/Preferences/com.apple.loginwindow autoLoginUser`). With FileVault on, automatic login is off, so after a restart someone has to log in; for planned restarts, `sudo fdesetup authrestart` keeps it running. On a laptop, only mention sleep while on the power adapter. Never change these settings yourself.

Elsewhere, pick the file in `schedule/` for where it runs: cron, launchd (macOS), a systemd timer (Linux), or `.github/workflows/bridge.yml` (and explain the trade-off: the device login becomes a GitHub secret). If the person wants it fresh (a sleep showing while it happens), run `python bridge.py --every 120` under `KeepAlive` or `Restart=always` instead: it syncs every 2 minutes, and right away when someone opens Miara. Otherwise every 15 minutes to an hour is plenty. Replace the example paths. Confirm one scheduled run worked by reading its log.

## Importing history on connection

When a family connects a baby monitor, sleep tracker or export file that already holds past days, weeks or months of records, make history import a first-class part of the bridge — both offered during setup and runnable later as `python bridge.py import` (without re-running setup).

- **Separate history import from live sync.** Keep recurring syncs on a small `LOOKBACK` window (hours to 2 days) and add a dedicated history path (`import --days N`, `--since ISO`, `--all`, `--dry-run`) that reads only historical endpoints (e.g. a calendar or sleep-summary endpoint, not live sensor/camera calls) and does not overwrite live-sync state (`last_sync`, open-sleep tracking, settling timers, or room-reading timestamps).
- **Walk backward in overlapping chunks.** Many services cap how much a single range query returns or limit retention by subscription tier. Fetch backward in fixed windows (e.g. 14–30 days) with a 24-hour overlap so overnight sleeps crossing a chunk boundary are never split; deduplicate items by vendor id before joining short wakes and mapping. Stop early when consecutive chunks come back empty (for `--all`) or once you reach the requested date or Miara's 3-year cutoff (`MAX_HISTORY_AGE`). Drop entries older than 3 years before sending and print how many were left out.
- **Skip overlaps by default (`on_overlap: "skip"`).** When importing history, pass `on_overlap="skip"` to `send()` (which sends `"on_overlap": "skip"` on `POST /events:batch`). Any historical sleep that overlaps a sleep already in Miara comes back `skipped` with `reason: "overlap"` instead of flooding Timeline with dozens of "Two versions" suggestions, while unlogged nights save cleanly. Offer `--on-overlap suggest` only if the person explicitly wants to review overlapping times.
- **Keep `source_event_id` consistent across live sync and history import.** Use the same deterministic vendor-id rule (e.g. `event_id(f"{baby_uid}:{first_piece_uid}")`) and pass any known recent sleep ids when importing across the live lookback boundary so re-running an import or overlapping the last 48 hours returns `unchanged` instead of creating duplicates.
- **Compact preview, then ask.** Never dump hundreds of JSON rows in setup or `--dry-run`. Show counts by kind and the date range (e.g. "84 sleeps, 12 diapers (2026-10-02 to 2026-12-04)"), note that sleeps overlapping existing Miara entries will be skipped, and ask before sending.
- **Checkpoint after every batch for the daily limit.** Miara allows 2,000 entries/day per connection (500/day on the sandbox), 500 per batch. Pass `on_batch_done=lambda st: save_state(state_path, st)` to `send()` so each finished batch is recorded in `state.json`. If a multi-month import hits `DailyLimit`, stop cleanly and tell the person they can run the same `import` command tomorrow to finish without re-sending what already succeeded.
- **Offer it during setup (and on web setup, if any).** In setup's check-and-send step, let the person choose how far back to pull (e.g. recent 2 days only, 7 days, 30 days, or all available) — or run the recent sync first and immediately offer to import older history. On serverless hosts with short request timeouts (like Vercel), run history imports in bounded chunks per request or cap the interactive window so a request never times out partway.

## Sending a care plan

Entries and readings are what happened. A **plan** is what the family or their clinician said to do ("nurse, then top up 30 ml, then pump, every 3 hours"); Miara shows it on Today with the next step and checks steps off from what gets logged. Send one only when a person gave the device or app a plan and wants it in Miara (a pump or feeding app with its own schedule, say). Never make one up, never fill one in from a device's defaults, and never write a plan from readings.

- **Scope.** `POST /plans` needs `write:plans`: `python bridge.py setup --plans`, or tick it in the app. A bridge that only sends entries doesn't ask for it. `GET /plans` reads plans back with today's rounds and needs `read`.
- **Rules.** Their words and numbers only: never suggest, work out or adjust an amount, a time, how often or a medicine, and never say whether a plan is right. Before sending, show the person the whole plan in plain words (every step, time and amount, how often, from when to when) and send only after they say yes. A `dose` step needs a medicine id the family already has in Miara; if the device doesn't know it, leave that step out and say so.
- **Shape.** One JSON document, version 1. The same `key` from the same bridge for the same child replaces the plan, so resending after a change is safe; a plan a parent paused stays paused. A field or step kind version 1 doesn't know is a `400` naming it.

```json
{
  "version": 1, "key": "triple-feeding", "title": "Feeding plan", "note": "From our lactation visit",
  "starts": "2026-11-30", "ends": "2026-12-14",
  "rules": [{
    "id": "round",
    "repeat": { "every": "3h", "from": { "last": "feed", "edge": "start" }, "night": { "between": ["23:00", "05:00"], "every": "4h" } },
    "steps": [
      { "id": "nurse", "kind": "nurse", "label": "Nurse", "note": "Both sides" },
      { "id": "top", "kind": "bottle", "label": "Top up", "amount": { "value": 30, "unit": "ml" }, "after": "previous", "within": "10m" },
      { "id": "pump", "kind": "pump", "duration": "15m", "after": "previous", "within": "20m", "skip": { "between": ["23:00", "05:00"] } }
    ]
  }]
}
```

Send it with `client.request("POST", "/plans", document)` (the client adds the idempotency key). `repeat` is `every` with `from`, or `at` (clock times like `["08:00", "14:00"]`). `kind` is one of `nurse`, `bottle`, `pump`, `sleep`, `diaper`, `dose`, `tummy_time`, `skin_to_skin`, `solids`, `activity`, `custom`. Amounts are `ml`, `oz`, `g`, `drops`, `mg`, `mcg` or `iu`; durations look like `10m` or `3h`. One-off steps go in `items`. End a plan with `POST /plans:end` and its `key`.

Test it on the sandbox first, like everything else. The full field list and what `GET /plans` reads back (`next`, `rounds`, `items`): https://getmiara.com/developers#up-next.

## Live baby monitor video and snapshots

A baby monitor bridge can also show the child's nursery camera right in Miara — on Today and inside the active sleep card — alongside the latest still frame and room readings (`room_temp_c`, `humidity`, `sound_db` from the last 30 minutes). Tapping Play opens live video muted by default, with optional nursery audio and full-screen zoom. Only parents and caregivers see it; viewers never do.

- **Scope.** Monitor endpoints need `write:monitors`: `python bridge.py setup --monitors`, or tick Baby monitor in the app. Don't ask for it unless the person wants their camera in Miara. The public sandbox token does not include `write:monitors`, so test entries and readings on the sandbox first, then test the camera against their real family once connected.
- **Rules.** Only connect a camera the person owns and asked to put in Miara. Never record, archive, upload or analyze video or audio anywhere outside the live WebRTC connection (or the single latest still frame to `POST /monitors:snapshot`): no cloud recording, no AI vision analysis, no cry or motion classification. Never put camera credentials or stream URLs in `raw`, logs or error messages.
- **Register the camera.** Call `POST /monitors` once per child on startup, and again whenever `status` (`online`, `offline`, `camera_off`, `busy`), `night_vision` (`true`, `false`, `null`) or `capabilities` (subset of `["video", "audio", "snapshot"]`) change:

```json
{
  "child_id": "...",
  "label": "Nursery camera",
  "capabilities": ["video", "audio", "snapshot"],
  "transport": "webrtc_signaled",
  "status": "online",
  "night_vision": true
}
```

- **Pick a transport.**
  - `webrtc_signaled` (recommended for a bridge running at home behind NAT): no open ports or public URL. Miara relays the SDP offer and answer over HTTPS and provides ephemeral TURN credentials alongside STUN.
  - `whep`: when the person already runs a reachable WHEP server (like go2rtc or MediaMTX). Set `stream_url` (and optional `stream_auth`, sent as `Authorization`; Miara prefixes `Bearer ` unless it already starts with `Bearer ` or `Basic `). Miara POSTs the SDP offer with `Content-Type: application/sdp` and `Accept: application/sdp`, and sends `DELETE` to the returned `Location` URL when video closes.
  - `hls`: when a reachable HLS `.m3u8` URL is available. Played natively on iOS and Android with optional `Authorization` from `stream_auth`.
  - `snapshot_only`: still frames via `POST /monitors:snapshot`, without live streaming.
- **How `webrtc_signaled` works.**
  1. **Stay awake on `GET /wait`.** A live camera bridge must keep running under LaunchAgent (`KeepAlive`) or systemd (`Restart=always`) — not cron. `GET /wait` answers `{"woken": true, "reason": ...}` within a second: handle `app_opened` (normal sync), `monitor_watch` (answer right away — the app times out after 20 seconds), `monitor_stop` (check sessions and stop any that ended), and `monitor_snapshot` (upload a fresh still frame).
  2. **Read the offer and ICE servers.** Call `GET /monitors:sessions` to get open sessions (`requested`, `answered`, `active`) and `ice_servers` (ephemeral Cloudflare TURN when configured, STUN fallback otherwise). Each `requested` session has `offer_sdp`: Unified Plan with `recvonly` video (and `recvonly` audio if `"audio"` is in `capabilities`) and ICE candidates already gathered.
  3. **Answer with send-only media (non-trickle).** Create a WebRTC peer connection using the returned `ice_servers`, attach send-only camera video (H.264 or VP8; H.264 uses hardware decode on iOS and Android) and optional Opus audio, wait for ICE gathering to finish completely (there is no trickle ICE endpoint), and post `answer_sdp` with `state: "answered"` to `POST /monitors:answer`. Send `state: "active"` once ICE connects, or `busy`, `offline` or `failed` with `error_code` (`stream_limit`, `camera_off`, `offline`, `failed`) if the camera can't stream. In Python, `aiortc` + PyAV (or `ffmpeg` / `go2rtc` feeding `aiortc`) is the usual way to bridge RTSP/RTMP/RTMPS feeds into `webrtc_signaled`.
  4. **Stop pulling video as soon as nobody's watching.** Don't stream from the camera while idle — start pulling on `monitor_watch`. While streaming, keep the `GET /wait` loop responsive (run WebRTC sessions in an `asyncio` loop or background thread) and check `GET /monitors:sessions` on `monitor_stop` and every 10–15 seconds. The app heartbeats every 15 seconds and Miara automatically closes stale sessions after 45 seconds. When a session is no longer listed, tear down its peer connection and stop pulling from the camera.
  5. **Respect the Live camera toggle.** A parent can turn **Live camera** off per connection in Miara without disabling sleep entries or room readings; Miara immediately ends active sessions and wakes the bridge with `monitor_stop`. Stop streaming and don't try to re-open a session.
- **Snapshots and removal.** Upload a fresh JPEG, PNG or WebP (<= 1.5 MB decoded; a ~720p JPEG is plenty) to `POST /monitors:snapshot` on startup, periodically (e.g. every few minutes while awake or during a sleep), and whenever `GET /wait` wakes with `monitor_snapshot`. Remove the camera cleanly with `POST /monitors:remove` (`{"child_id": "..."}`) if the person removes it.
- **Nanit & Mac notch monitor.** If the person is connecting a **Nanit** camera or wants the live Mac notch nap viewer (`NanitMac`), don't rebuild it from scratch — use https://github.com/noahpresler/nanit-bridge and follow its guided `nanit-setup` skill (`skills/nanit-setup/SKILL.md`) to set up `nanit-bridge`, local/Tailscale pairing (`bridge.py pair`), and the Mac app.

Full reference: https://getmiara.com/developers#monitors.

## When something goes wrong

- `token` or `scope` errors: wrong or expired token, or the scope or child wasn't ticked. They make a new connection in the app.
- `daily_limit`: stop. The next day's run picks up.
- Everything `rejected` for one reason: fix `map`, don't retry.
- An entry someone deleted in Miara comes back `skipped` when it's sent again, and stays deleted. Never resend it under a new id.
- A library prints tokens or noisy warnings: turn its logging down to errors.
- Data looks wrong in the app: the person can turn the connection off or undo everything it wrote from the same settings screen. Fix and resend; `source_event_id` makes it update rather than duplicate.
