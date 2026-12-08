# Handover: KurTest (test monitor)

Written 2026-12-08 when the "Smart Home" Claude project was replaced. Usage is in the README and `docs/`.

## Goal and finish line

Every test run in Kurt's projects shows live on one page. It stays when Thread Monitor is retired.

- [ ] Every project's suites report through `kurtest` / `testwatch`.

## What is live today

- Server on the **Mac mini**, port 7357; public through the Cloudflare tunnel as `tests.kvach.co`.
- Checked 2026-12-08 ~00:30 UTC: `https://tests.kvach.co/healthz` answered `{"ok":true}`; `/` answered 401 without the token.
- npm serves `kurtest` 0.1.0, same as `main` (`6c19d05`). Which commit the mini runs: unverified.

## Open work

- No open issues or pull requests (checked 2026-12-08).

## Waiting on Kurt

- Nothing.

## People

- **Kurt** (owner): asks for changes and approves merges.

## Decisions that still bind

- Tests run where Kurt can see them, never silently (his global rule). Suites use the convention in `docs/convention.md`.

## How to deploy and how to check it worked

On the **Mac mini**: update the global package (`npm i -g kurtest`), then `kurtest service install` restarts the
service (the LaunchAgent name, `dev.kurtest` or the older `org.testmonitor`, is unverified). Check
`curl https://tests.kvach.co/healthz` and a `kurtest -- <command>` run showing on the page.

## Only in memory

- Cloud threads need the test page's URL and token (`TESTMONITOR_TOKEN`) to report; without them, run tests on the mini.

## Dead ends

- None recorded.
