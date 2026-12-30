# Changelog

## 1.0.5 — 2026-12-30

- Compatibility: raised `engines.dsh` from `>=0.2.2-rc.1 <0.3.0` to `^0.4.0-rc.2`. DeepSeek Harness 0.4.0-rc.2 refused 1.0.4 as incompatible before loading it; the plugin code itself needed no changes.
- Verified against 0.4.0-rc.2: the `conversation.header.leading` slot, `sessions.retain()` / `loadThrough()`, `uiWorkspace.openSession()` and the conversation DOM attributes (`data-conversation-session`, `data-chat-turn`, `data-conversation-scroll`, `data-composer-seat`, `data-chat-turn-spacer`) are all still present.

## 1.0.4 — 2026-11-21

- Fixed: a reloaded Host half could fail the whole entry with `webserver: duplicate exact route`. Route mounting now reuses a path that is still bound by the previous instance and logs it, instead of throwing away the plugin.
- Other registration errors are still rethrown, so genuine faults stay visible.

## 1.0.3 — 2026-11-21

- Added: `engines.dsh` (`>=0.2.2-rc.1 <0.3.0`; widened to `^0.4.0-rc.2` in 1.0.5). Harness builds that cannot verify a plugin's requirements accept it silently; declaring the range makes DSH report an explicit incompatibility next time a breaking release lands, instead of failing quietly at runtime.
- No functional change.

## 1.0.2 — 2026-11-11

- Fixed: every row in one long conversation landed on the first occurrence of the needle. The transcript mounts only a window of turns, so counting occurrences in the DOM could never reach the real one.
- Added: the client calls loadThrough(seq) on the session face before locating, so the exact event is mounted first; the fallbacks are "page up until the history stops growing", ordinal counting, and finally matching the words around the hit.
- Fixed: locating was scoped to the whole document and could highlight the same word inside another, hidden session. It now stays inside the clicked session's own subtree.
- Added: opt-in diagnostics — localStorage.setItem('dsg:diag', '1') records the locate pipeline to %TEMP%\\dsh-session-grep-diag.log; silent by default.

## 1.0.1 — 2026-11-09

- Fixed: cross-session results were unreachable. Search stopped as soon as the row limit was reached, so the longest conversation (scanned first) filled the whole list. Hits are now collected per session and merged round-robin by newest match.
- Fixed: one row per event with an "N matches" count, instead of repeating the same event for every occurrence.
- Fixed: selecting a row could be swallowed by the input blur; selection now runs on `mousedown`.
- Fixed: side threads (`Side: …`) open through their durable `subagent.address` when a bare session id does not navigate.
- Changed: rows show the session suffix; a hit already on screen only scrolls and highlights instead of navigating.
- Added: `navFailed` string in both locales.

## 1.0.0 — 2026-11-09

First release.

- Host service `dsh-session-grep` with `GET /dsh-session-grep/api/search`, `/sessions` and `/health`.
- Decodes the multi-frame `session.v4.jsonl.zstd` log format and caches parses by `mtime + size`.
- Literal, case-insensitive substring matching (Chinese fragments included), 3 hits per message, 40 rows max.
- Client search pill in `conversation.header.leading`: debounced query, keyboard navigation, match highlight, open-and-flash on select.
- Optional tool call / tool result / reasoning coverage.
- English and Chinese interface strings.
