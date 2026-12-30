# Shared with Me — Web Production Happy Path Smoke

Ran on https://web.plaud.ai — production, US lane (backend api.plaud.ai). Existing 4.0 shares; navigation/list, full reading/playback, summary-only rendering, global and scoped search.

5 PASS / 0 FAIL / 0 BLOCKED.

- SW-001: PASS — Library Shared with Me opens the received list with the existing QA recording
- SW-016: PASS — Shared summary and transcript load; audio advances; attribution and read-only controls are correct
- SW-017: PASS — Summary-only share renders its summary without an audio/transcript entrance
- TEA-4336: PASS — Exact-title global search shows Shared by and opens the expected recording on the share route
- TEA-4334: PASS — Location = Shared with me returns the expected QA shares and excludes own/Team files

Run: 12/30/2026, 9:37:03 AM PST to 12/30/2026, 9:37:37 AM PST.

Doctor: {"checks":[{"name":"live QA processes","ok":true,"detail":"No other live SW regression process","at":"2026-12-30T17:37:03.723Z"},{"name":"target","ok":true,"detail":"Exact web and API environment pinned; https://web.plaud.ai / api.plaud.ai","at":"2026-12-30T17:37:03.723Z"},{"name":"NO_AI","ok":true,"detail":"NO_AI=1; recording/search/read-only scope","at":"2026-12-30T17:37:03.723Z"},{"name":"STAGE_OWNER identity","ok":true,"detail":"Exact expected account and workspace verified","at":"2026-12-30T17:37:05.677Z"},{"name":"STAGE_RECIP identity","ok":true,"detail":"Exact expected account and workspace verified","at":"2026-12-30T17:37:06.592Z"},{"name":"Shared with Me list gate","ok":true,"detail":"HTTP 200 / business 0","at":"2026-12-30T17:37:07.561Z"},{"name":"STAGE_OWNER 4.0","ok":true,"detail":"4.0 Library and sidebar rendered","at":"2026-12-30T17:37:07.980Z"},{"name":"STAGE_RECIP 4.0","ok":true,"detail":"4.0 Library and sidebar rendered","at":"2026-12-30T17:37:08.383Z"},{"name":"reusable QA candidate","ok":true,"detail":"Existing recording candidate selected; owner file and recipient invitation are verified next","at":"2026-12-30T17:37:08.384Z"},{"name":"recipient invitation","ok":true,"detail":"Existing private share must include the exact recipient account","at":"2026-12-30T17:37:08.587Z"},{"name":"4.0 recording/share","ok":true,"detail":"Existing 4.0 file object and private invite share verified through v4 file detail and current share metadata","at":"2026-12-30T17:37:08.588Z"}],"receivedListReady":true,"elapsedMs":3859,"coreReady":true,"selectedReady":true}

Report: https://michael-deen.github.io/plaud-audit-log-report/shared-with-me-production-smoke-20261230/

No mutations; existing QA shares preserved.
