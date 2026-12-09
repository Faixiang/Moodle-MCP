# Changelog

All notable changes to **Moodle-MCP** (`moodle-mcp`, `server.py`, `SERVER_VERSION`).

This file is written for two audiences:

1. **Humans** who want to know what each release contains and *why it was made*.
2. **AI agents / MCP clients** that need to know *what each release changes about how the server should be driven* — which tool to call, in what order, and which traps to avoid.

Dates follow the repository commit history and the entries previously published in `README.md`. Releases are not tagged in `git`; every version maps 1:1 to the `SERVER_VERSION` constant in `server.py` and to the commit that bumped it.

- Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
- Versioning: [Semantic Versioning](https://semver.org/)
- Full tool reference: [README.md](README.md) · [中文版本](CHANGELOG.zh-TW.md)

---

## Version overview

| Version | Date | Type | Tools | Breaking | One-line reason |
|---|---|---|---|---|---|
| **1.5.0** | 2026-12-07 | Infrastructure / fix | 10 | No | The site put Cloudflare in front of the Web Service API; `urllib` was blocked with `403 Just a moment...`, so the request layer was rebuilt on `curl_cffi` with browser TLS impersonation and session reuse. |
| **1.4.0** | 2026-11-01 | Feature | 10 | No | Onboarding was the biggest drop-off point: no self-check for a broken `config.json`, no in-band guide for obtaining a token. Added `moodle_config_status` and `moodle_setup_guide`. Repository renamed to `Moodle-MCP`. |
| **1.3.0** | 2026-10-27 | Feature | 8 | No | Quizzes were reported as "unverifiable", so agents silently missed unsubmitted quizzes. Added `moodle_quiz_status` on top of `mod_quiz_get_user_attempts`. |
| **1.2.0** | 2026-10-27 | Fix | 7 | No | Files were landing in the wrong week folder: `section_week()` fell back to a positional index, so a section titled `7. Binary Search Tree` could be shifted into week 6 and `Online Judge Questions` was renumbered as a week. |
| **1.1.0** | 2026-10-27 | Feature | 7 | No | Reading a course tree file-by-file in the chat was unusable; agents needed a way to mirror a whole week onto disk. Added `moodle_download_week`, tokenised file URLs, and assignment attachments in the listing. |
| **1.0.0** | 2026-10-27 | Initial | 6 | — | First release: the Moodle REST Web Service exposed as six read-only MCP tools, standard library only. |

Tool count progression: **6 → 7 → 7 → 8 → 10 → 10**.

---

## [1.5.0] — 2026-12-07

**Type:** infrastructure / fix · **Tools:** 10 (unchanged) · **Breaking:** no · **Commit:** `e126dfc` (docs `15238e4`, `fb245a3`)

### Why

The Moodle site moved behind a Cloudflare WAF. The server talked to the REST endpoint with `urllib.request`, whose TLS fingerprint and header order do not look like a browser, so every request was answered with an HTML challenge page (`Just a moment...`) instead of JSON, surfacing as HTTP `403`.

The failure was easy to misdiagnose, because it looked exactly like a bad token:

- a token that was genuinely invalid returns `invalidtoken`;
- a token that lacked Web Service function authorisation returns `webservice_access_exception`;
- a WAF challenge returns `403` **before** Moodle ever sees the token.

Diagnosis at the time: the same token validated fine through a browser-fingerprint client (`stealthy_fetch` with Cloudflare solving), which proved the credential and the service authorisation were healthy and the blocker was purely the request layer.

### What changed

**Added**

- Optional import of `curl_cffi` (`from curl_cffi import requests as _cf_requests`), guarded so the server still starts when the package is absent.
- `IMPERSONATE = "chrome"` — browser TLS fingerprint and header profile.
- `cf_client(fresh=False)` — a single process-wide `requests.Session` reused across calls, so the `cf_clearance` cookie obtained on the first challenge keeps being sent.
- Session rebuild + one transparent retry on `403` / `429`.

**Changed**

- `moodle_call()` and `fetch_to_file()` now route through the shared `curl_cffi` session instead of opening a raw `urllib` request.
- `SERVER_VERSION` bumped to `1.5.0`.

**Preserved**

- Zero **required** dependencies: when `curl_cffi` is missing, the original `urllib` path is used unchanged.
- No change to any tool's name, arguments, return shape or rendering. This release is invisible to a well-behaved agent.

### Verified after the release

| Check | Result |
|---|---|
| `moodle_site_info` | `200`, site *Saint Francis University*, Moodle 4.3.6, 435 functions |
| `moodle_list_courses` | 20 courses, including 6 for the current term |
| `moodle_pending_assignments(ahead_days=30)` | 87 items |
| `moodle_quiz_status(course_ids=[28295])` | 12 quizzes with attempt state and best grade |
| `moodle_download_week` listing mode | file list with sizes and source sections |
| `fetch_to_file` | downloaded a 4,824,654-byte PDF as `application/pdf` |

### Agent usage notes

- **Do not rotate the token when you see `403 Just a moment...`.** Fetch `moodle_site_info` first: a WAF page is HTML, not a Moodle exception. Rotating the token does not help and destroys a working credential.
- **The runtime must actually have `curl_cffi` installed.** Without it the server silently degrades to the `urllib` path and the `403` returns. On a self-hosted runtime: `pip install curl_cffi`. Check with `moodle_config_status` plus one real call — the tool list alone does not prove which transport is in use.
- **Never create a session per request.** A fresh session has no `cf_clearance` and gets challenged; the whole point of the singleton is cookie continuity. If you fork or rewrite the request code, keep `cf_client()` shared.
- **After editing `server.py`, reconnect the MCP server** (disable → enable, or restart the client). A running stdio server keeps the old module in memory; a code change without a reconnect is not live.
- **On repeated `403`/`429`, stop after two attempts** and report. The retry inside the server is deliberately single-shot; hammering the WAF escalates to a longer block.
- `webservice_access_exception` is **not** a transport problem — it means the token's service lacks authorisation for that function. Do not treat it as a Cloudflare case.

### Upgrade action

```bash
pip install curl_cffi      # optional but required behind Cloudflare
# then reconnect the MCP server
```

Nothing else changes: same `config.json`, same tools, same output.

---

## [1.4.0] — 2026-11-01

**Type:** feature · **Tools:** 8 → 10 · **Breaking:** no · **Commit:** `1546a70`

### Why

Two real-world support problems kept repeating:

1. A server that starts but returns nothing is usually a broken `config.json` (wrong path, BOM, unparsable JSON, placeholder token, environment variable overriding the file). There was no way to tell *which* of those it was without reading the file by hand.
2. New users did not know how to obtain a Web Service token at all, and the SSO login path is not obvious — the token page is only reachable while signed in, and a browser SSO session does not hand you a token.

Both problems were previously solved by a human walking through it in chat. This release moves that knowledge into the server itself.

### What changed

**Added**

- `moodle_config_status` — self-check with no token required: resolved `config.json` path, existence, parse result, `MOODLE_URL` / `MOODLE_TOKEN` environment variables, effective URL, where the token came from (file / env / placeholder), whether it is still a placeholder, and its length. **The token is masked to the first 4 characters.**
- `moodle_setup_guide` — step-by-step token acquisition (browser UI path, SSO caveat, `config.json` vs environment variable), always callable, needs no token.

**Changed**

- Repository renamed to **`Moodle-MCP`**; `SERVER_VERSION` → `1.4.0`.

### Agent usage notes

- **`TOKEN_MISSING` is a routing instruction, not an error to report.** Call `moodle_config_status` first, follow its verdict, and only then hand the user `moodle_setup_guide`. Do not paste the guide before diagnosing — usually the token exists and only the path or the variable precedence is wrong.
- **Never echo the token.** `config_status` already masks it. When you write a new token, report length and a masked preview only (`3f26****`).
- Relay `moodle_setup_guide` **one step at a time**, not as a wall of text; the SSO caveat is the step people skip.
- When both a file token and `MOODLE_TOKEN` exist, the environment variable wins — check `config_status` before editing `config.json` and concluding "nothing happened".

### Upgrade action

None. Reconnect the MCP server so the two new tools are registered (expected `tool_count = 10`).

---

## [1.3.0] — 2026-10-27

**Type:** feature · **Tools:** 7 → 8 · **Breaking:** no · **Commit:** `f7c8ce9` (docs `72f13bf`)

### Why

Quizzes live in `mod_quiz`, which the assignment API does not cover. Every quiz was therefore reported as "cannot be verified" — grouped together with Turnitin as an unavoidable blind spot. In practice that meant an agent could finish a course check, declare everything fine, and miss a quiz that had never been attempted.

`mod_quiz_get_user_attempts` closes that gap for quizzes; only `turnitintooltwo` remains genuinely outside the standard Web Service surface.

### What changed

**Added**

- `moodle_quiz_status` — per quiz: state (`submitted` / `in_progress` / `not_attempted` / `attempt_abandoned`), attempt count, best grade, open/close window, time limit, and a `window closed` flag. Filters: `course_ids`, `only_pending`.

**Changed**

- `moodle_weekly_digest` now points at `moodle_quiz_status` instead of calling quizzes unverifiable.
- `SERVER_VERSION` → `1.3.0`.

### Agent usage notes

- **Pair the two calls, always.** `moodle_pending_assignments` covers assignments only; a course check that omits `moodle_quiz_status` is incomplete by construction. Use `only_pending=true` for a fast "what is still open" pass.
- **`submitted` means done — including resits.** A quiz whose window was extended for a resit (a later close date on an older quiz) is normal; once an attempt is submitted, record it as complete and never report it as missed.
- **Distinguish three states that look similar:** `not_attempted` with an open window = actionable; `not_attempted` with `window closed` = historically missed, worth reporting but not actionable; `in_progress` = an attempt exists but was never submitted — check it before the window closes.
- **Best grade, not last grade** is what the tool returns; do not recompute an average from attempts.
- Turnitin remains a documented blind spot. Say "not verifiable through the API", not "not submitted".

### Upgrade action

None. Reconnect to register the 8th tool.

---

## [1.2.0] — 2026-10-27

**Type:** fix · **Tools:** 7 (unchanged) · **Breaking:** no · **Commit:** `176a4b5`

### Why

Week numbers were derived from section position when a title did not parse cleanly. On real courses this silently misfiled content:

- a section titled `7. Binary Search Tree` that failed the numeric parse fell back to "previous index + 1" and landed in the wrong week;
- overview blocks such as `General`, `Project Submission`, `Online Judge Questions` carry no week number at all but were renumbered as if they were weeks, shifting every later section by one.

The consequence was worse than a cosmetic bug: files downloaded into `Week N` folders were placed in the wrong week, and a later sync compared the wrong directories and reported false differences.

### What changed

**Fixed**

- `section_week()` reads the week number **from the section title only**; the positional fallback was removed.
- New `section_label()` keeps unnumbered blocks under their own name instead of inventing a week number.
- Title parsing accepts `Week` / `Unit` / `Lesson` / `Chapter` / `Topic` and bare number prefixes (`7. Binary Search Tree`).

**Note**

- Folder layout on disk therefore includes non-week folders (e.g. `Online Judge Questions/`) next to `Week N/`. This is intentional and must not be "corrected" by an agent.

### Agent usage notes

- **Do not infer the week number from directory order.** Enumerate sections via `moodle_course_files` / `moodle_download_week`, and treat unnumbered block names as first-class folders.
- **Verify a week exists before mirroring it:** call `moodle_download_week` **without** `dest_root` (listing mode) first. It returns what *would* be downloaded and fails cheaply when the week does not exist.
- File names may carry a `_<32-hex>` suffix; strip it before comparing against a local directory, otherwise every file looks missing.
- Same name, different byte size → report as "needs confirmation". Never overwrite; the difference is usually a revised PDF.

### Upgrade action

None. If you previously synced with 1.1.0, re-run the listing pass for the affected courses and re-check week folders — misplaced files from the old numbering are not migrated automatically.

---

## [1.1.0] — 2026-10-27

**Type:** feature · **Tools:** 6 → 7 · **Breaking:** no · **Commit:** `8ccc46a`

### Why

`moodle_course_files` returned metadata only. Reading a course meant asking the agent to open dozens of links one by one, and two things were missing for a real mirror:

- `pluginfile` URLs came back without a token, so they were not directly fetchable;
- assignment briefs (`introattachments`) were not part of the listing at all, so the very files a student needs disappeared from the tree.

### What changed

**Added**

- `moodle_download_week` — download one week (`week=6`, `"Week 6"`) or all of them (`week=all`) into a local root, creating `Week N` subfolders, verifying sizes, and skipping files already present. Omitting `dest_root` returns a dry-run listing.
- Assignment attachments merged into the file listing (`mod_assign_get_assignments` → `introattachments`).

**Changed**

- `pluginfile` URLs now carry the token and can be fetched directly.
- `SERVER_VERSION` → `1.1.0`.

### Agent usage notes

- **Always dry-run first** (no `dest_root`), then download. It is the cheapest way to confirm the week exists and to size the operation.
- **Compare by name *and* size.** Identical size = skip; different size = report, do not overwrite. After a download, re-check the byte count and delete a truncated file rather than leaving a corrupt copy in the tree.
- `week=all` is a bulk operation: it is fine for a first mirror, wasteful for a routine check. For routine checks, diff the listing against disk and download only what is missing.
- The downloader writes files the user asked for — it is not a cache. Do not point it at a temporary directory when the user expects a course folder.

### Upgrade action

None.

---

## [1.0.0] — 2026-10-27

**Type:** initial release · **Tools:** 6 · **Commit:** `d3dcf70`

### Why

Reading Moodle through a browser is slow, stateful and hard to automate: dashboards hide deadlines, the file tree needs clicks, and there is no machine-readable answer to "what is due". The Moodle Web Service already exposes everything needed over REST, but no MCP front end existed for it.

### What shipped

Six read-only tools over `webservice/rest/server.php`, standard library only:

| Tool | Purpose |
|---|---|
| `moodle_site_info` | Validate the token; site name, version, current user, callable functions |
| `moodle_list_courses` | Every enrolled course (id, shortname, fullname) |
| `moodle_recent_updates` | Content added/changed in the last N days |
| `moodle_pending_assignments` | Unsubmitted work split into due-soon / overdue / no-pressure |
| `moodle_course_files` | Section structure and files of one course (metadata only) |
| `moodle_weekly_digest` | One-shot brief: recent + due soon + overdue + counts |

Design constraints that still hold: stdio JSON-RPC 2.0, every log line to `stderr` (stdout carries frames only), `config.json` next to `server.py`, `MOODLE_URL` / `MOODLE_TOKEN` override it, and **no write operations of any kind**.

### Agent usage notes

- **Start with `moodle_site_info`** on any new install. It is both a health check and a capability report: if the account may not call a function, it does not appear in the list.
- **`moodle_weekly_digest` is the best single entry point** for "what is going on" — it aggregates updates, due-soon, overdue and counts in one round-trip.
- **Every tool is read-only.** There is no way to submit, edit or delete coursework through this server, by design. If a user asks for a submission, say so explicitly instead of trying.
- `moodle_recent_updates` may return `name`-less items (`configuration`, `discussions`) with `未设置` / null timestamps on some sites: `core_course_get_updates_since` does not always return `name` or `url`. This is a site-side data gap, not a server bug.

### Upgrade action

Not applicable.

---

## Upgrade paths

| From → To | Required action | Notes |
|---|---|---|
| 1.0.x → 1.1.x | Reconnect | New tool `moodle_download_week`; contains fixes for tokenised URLs and assignment attachments |
| 1.1.x → 1.2.x | Reconnect, then re-verify week folders | Numbering changed; already-downloaded files are **not** relocated |
| 1.2.x → 1.3.x | Reconnect | New tool `moodle_quiz_status`; course checks should now include it |
| 1.3.x → 1.4.x | Reconnect | New tools `moodle_config_status`, `moodle_setup_guide`; repository renamed |
| 1.4.x → 1.5.x | `pip install curl_cffi` + reconnect | Behind Cloudflare the library is effectively mandatory; without it the server degrades to `urllib` and returns `403` |
| 1.0.x → 1.5.x | All of the above | `config.json` format is unchanged across every version |

Nothing in this project has ever required a `config.json` migration. Tokens remain `{ "url": ..., "token": ... }`.

---

## Known limitations (all versions)

| Limitation | Impact | Workaround |
|---|---|---|
| Turnitin (`turnitintooltwo`) is outside the standard Web Service surface | Submission state cannot be verified | Report as "not verifiable via API"; ask the user to check the Turnitin block manually |
| `core_course_get_updates_since` may omit `name` / `url` | Digest rows can read `configuration`, `discussions`, `未设置` | Treat as a site data gap; identifying items requires parsing `itemids` per component |
| Courses without week structure (block/board layout) | No `Week N` folders exist | Tools return sections as-is; do not invent a week number |
| Read-only by design | Cannot submit, edit or delete | Intentionally out of scope — a leaked token cannot damage coursework |
| Cloudflare-protected sites depend on `curl_cffi` | Missing library → `403` | `pip install curl_cffi` and reconnect |

---

## Version policy

- `MAJOR` — a tool is removed or its arguments/return shape change incompatibly.
- `MINOR` — a new tool, or new behaviour in an existing tool.
- `PATCH` — fixes and documentation with no interface change.

`SERVER_VERSION` in `server.py` is the single source of truth and must be bumped together with this file. Releases are currently not tagged in `git`; the version constant and the commit that bumps it serve as the tag.
