# Sentinel: consortium fraud-intelligence ledger

Banks share reports about mule accounts on a Hyperledger Fabric ledger, and every payment is checked
against them before money moves.

![Sentinel architecture](docs/architecture.png)

## What it does

- **Passkey sign-in.** No passwords and no SMS OTPs.
- **Explainable risk score (0-100)** for each payment: allow, step-up or sandbox.
- **Shared mule reports.** A report is CONFIRMED only when two banks agree.
- **Fraud ops** review queue, with a read-only copilot that cites its sources.
- **Private payment records.** Only the two banks involved see the details.
- **Tamper-evident audit log** (hash chain and Ed25519 signatures).

This is a demo build. Telecom, SIM-swap, device and coaching signals are mocked or injected by an
operator, and the tokens in `docker-compose.yml` are demo values.

## Tech stack

| Part | Built with |
|---|---|
| `web/` | React, TypeScript, Vite, WebAuthn |
| `api/` | Python, FastAPI, PostgreSQL |
| `audit/` | Python, FastAPI, PostgreSQL |
| `ledger-gateway/` | Node.js, TypeScript, Fabric Gateway SDK |
| `chaincode/fraudintel/` | TypeScript on Hyperledger Fabric 2.5 |

## Quick start

You need Docker, Node.js 20 or later, and Fablo. On Windows, run everything inside WSL2, not PowerShell.
The smoke scripts also use `jq` and `openssl`.

```bash
git clone https://github.com/anuraggavit24/sentinel.git && cd sentinel
(cd chaincode/fraudintel && npm install && npm run build)   # dist/ is git-ignored
fablo up                                                     # starts the Fabric network
docker compose up -d --build                                 # Postgres, APIs, ledger gateway
cd web && npm install && npm run dev
```

Open http://localhost:5173, or http://localhost:5173/#/demo for the three-bank story.

## Tests

| Suite | Command | Result (29 Dec 2026) |
|---|---|---|
| Chaincode | `cd chaincode/fraudintel && npm test` | 37 passed |
| Ledger gateway | `cd ledger-gateway && npm test` | 60 passed, 1 skipped |
| Risk API (needs Postgres) | `cd api && pytest -q` | 278 passed |
| Audit log (needs Postgres) | `cd audit && python -m pytest -q` | 16 passed |

Run `npm install` first in each Node folder. The Python suites need each folder's `requirements-dev.txt`
and a test database. The Postgres in `docker-compose.yml` is not published to your machine, so start one:

```bash
docker run -d --name sentinel-testdb -p 127.0.0.1:5432:5432 \
  -e POSTGRES_USER=sentinel -e POSTGRES_PASSWORD=sentinel -e POSTGRES_DB=sentinel_test postgres:16-alpine
docker exec sentinel-testdb createdb -U sentinel audit_test
export DATABASE_URL=postgresql://sentinel:sentinel@localhost:5432/sentinel_test   # audit_test for audit/
```

The chaincode tests include the queryPayee contract with the risk API and these attack tests:
- two-sandbox poisoning
- one bank plus a sandbox capture
- a dispute escalated through the Regulator
- partial writes from failed transactions

The test stub mirrors Fabric's commit model: reads never see uncommitted writes,
and a failed transaction leaves no writes behind.

## Scenario 4 on the live network

```bash
cd ~/sentinel
fablo up                      # first time, or after fablo down
./scripts/scenario4.sh        # report, confirm, poisoning, disputes, referee limits, chaos test
```

Uses Fabric 2.5.16 (2.5.15+ is required for Docker Engine 29).

## Audit-log service (step 8)

Each bank keeps an append-only log of its decisions in Postgres. Every entry stores the previous
entry's hash and an Ed25519 signature. The chain head can be anchored on the ledger with
`anchorAuditRoot` (the app does not do this automatically yet; `scripts/scenario4.sh` does), and `/verify`
checks the chain and any anchor you pass to it.

| Attack | Hash chain alone | With on-chain anchor |
|---|---|---|
| Edit a row directly in Postgres | caught (hash mismatch at that entry) | caught |
| Insider with DB access **and** the signing key rewrites and re-signs | **not caught** | caught, **for entries at or before the last anchor** |
| Same insider rewrites entries added **after** the last anchor | not caught | **not caught** until the next anchor (anchor often) |

Writes to the audit service need the `x-audit-token` header (`AUDIT_TOKEN`). The service signs whatever
it is given, so without the token anyone who can reach the port could append forged entries that verify.
Both services listen on `127.0.0.1` only.

```bash
docker compose up -d --build   # from the repo root: Postgres, audit API (:8800), Sentinel API (:8000)
```

Tests (unit tests always run; API tests need a Postgres via `DATABASE_URL`):

```bash
cd audit
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
DATABASE_URL=postgresql://sentinel:sentinel@localhost:5432/audit_test python -m pytest -q
```

`DEMO_INSIDER=1` enables `/demo/insider-rewrite` for the demo only. The signing seed in
`docker-compose.yml` is a demo value; a real bank would keep the key in an HSM.

## Phase 2 · Module 1: passwordless login (passkeys)

No passwords and no SMS OTPs. Users register and sign in with a passkey (Windows Hello, Touch ID,
an Android phone or a security key). The private key never leaves the device; the server stores
only the public key.

| Part | Where | What it does |
|---|---|---|
| `api/` | FastAPI + py_webauthn + Postgres | Registration, sign-in, devices, sessions; audit events to the audit log |
| `web/` | React + Vite + @simplewebauthn/browser | Sign-up, sign-in, manage passkeys and sessions |

Security rules enforced (each one has a test):
- Challenges are single use and expire after 5 minutes (replay is rejected).
- The browser origin and relying-party ID must match (a phishing site's response is rejected).
- User verification is required (fingerprint, face or PIN, not just a tap).
- Passkeys are discoverable, so sign-in options never list credential IDs. The options are identical
  for every caller, and sign-in works with or without typing a username.
- A passkey from another account cannot sign in to yours (credential ID, typed username and user handle must all agree).
- A sign counter that goes backwards is rejected as a possibly cloned authenticator, and the alert is
  recorded even though the login fails. Synced passkeys (Google, Apple, Windows Hello) usually report a
  counter of 0, which turns this check off; it mainly protects hardware security keys.
- You cannot remove your only passkey, even with two removals racing (the user's passkeys are locked first).
  Removing a passkey ends the sessions opened with it.
- Session tokens are random, stored only as SHA-256 hashes, and sent in an httpOnly cookie.

Known limit: **registration** still reveals whether a username is taken (it has to say "taken").
Hiding that needs email or phone verification before sign-up.

### Audit events: transactional outbox

Every security event (registered, signed in, cloned authenticator, device added or removed, session revoked,
logout) is written to `audit_outbox` **in the same database transaction** as the action. A background drainer
forwards events to the audit-log service in order and retries while it is down. Events about rejected requests
(cloned authenticator) are written on a separate connection so they survive the rollback.
`GET /health` reports `auditBacklog`, the number of events not yet delivered.

### Run it

```bash
docker compose up -d --build          # repo root
cd web && npm install && npm run dev  # then open http://localhost:5173 in Chrome or Edge on Windows
```

### Tests

```bash
cd api && python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements-dev.txt
DATABASE_URL=postgresql://sentinel:sentinel@localhost:5432/sentinel_test pytest -q   # needs Postgres
```

24 API tests (ceremonies, replay, phishing origin, enumeration, clone alert, forged clone alert, removal race, outbox outage, idempotent delivery)
and 13 audit-service tests.

The tests use a software authenticator (`api/tests/soft_authenticator.py`) that produces real
P-256 keys, CBOR and signatures, so every ceremony is verified exactly as a browser's would be.
`web/e2e/passkey.e2e.mjs` drives the real UI in Chrome with a virtual authenticator.

## Security review log

Bugs found in review after Module 1 shipped, each with the test that proves the fix.

| # | Bug | Impact | Fix | Test |
|---|---|---|---|---|
| 1 | Clone alert queued as a FastAPI background task, then the endpoint raised | Background tasks only run on a normal return, so the most important alert was **never recorded** | Transactional outbox; rejected-request events written on their own connection | `test_counter_rollback_flags_a_cloned_authenticator` (checks the event, not just the 400) |
| 2 | Login options listed a real user's credential IDs and an unknown user's as empty | Anyone could tell which usernames exist from one request; the README claimed the opposite | Discoverable passkeys; login options identical for everyone, database not queried | enumeration test compares a real and an unknown user |
| 3 | Audit service signed any write and was reachable on the network | Anyone on the same Wi-Fi could append forged, validly signed entries | `x-audit-token` (constant-time compare); ports bound to 127.0.0.1 | `test_writes_require_the_token_when_configured` |
| 4 | Two concurrent passkey removals | Account left with zero passkeys (locked out) | Lock the user's passkeys `FOR UPDATE` first | removal race test (second connection holds the lock) |
| 5 | py_webauthn checks the sign counter **before** the signature | A forged response (attacker's key, known credential ID, low counter) logged a "cloned authenticator" alert against an innocent user; in Module 2 that alert raises their risk score | Verify the signature first (counter check off), then compare counters ourselves | `test_forged_rollback_with_bad_signature_does_not_raise_a_clone_alert` |
| 6 | Audit service with no `AUDIT_TOKEN` accepted unauthenticated writes | A forgotten setting silently opened the log | Fail closed: 503 unless `AUDIT_ALLOW_UNAUTHENTICATED=1` (tests only) | `test_writes_are_refused_when_no_token_is_configured` |
| 7 | Outbox delivery was at-least-once with no deduplication | A crash after the audit service stored an event but before it was marked sent wrote the event **twice** into the hash chain | Stable `idempotencyKey` per outbox row; the audit service stores a repeat once | `test_retried_delivery_with_same_idempotency_key_is_stored_once`, `test_drainer_sends_a_stable_idempotency_key_per_event` |

| 8 | A payee became "known" after any completed payment, of any size, at any time | The ₹1 "verification" trick: coached ₹90,000 payment went from step_up (65) to allow (35) | Trust needs ≥ ₹500, > 24 h old, no coaching signals | `test_one_rupee_test_payment_does_not_unlock_a_large_coached_payment` and 3 more |
| 9 | No rule on the total sent to one payee | 3 × ₹9,999 on a call all allowed | Running 24 h total per untrusted payee and across untrusted payees | `test_splitting_a_large_amount_on_a_call_is_caught`, `test_spreading_money_over_many_new_payees_adds_up` |
| 10 | Customer-facing reason named the FRI category | Any customer could look up a number's FRI rating | Customer sees a generic telecom warning; category, points and score only in the analyst view | `test_customer_cannot_read_fri_category` |
| 11 | The session being scored controlled its own demo signals | An attacker in the session could clear the SIM-swap signal | Operator token, per-session endpoint; old endpoint removed | `test_session_cannot_change_its_own_signals` |
| 12 | Scoring had no idempotency | Double-click or network retry paid twice | Required `Idempotency-Key`, stored response, unique index | `test_retry_with_same_idempotency_key_does_not_pay_twice`, `test_parallel_duplicate_submits_create_one_payment` |
| 13 | Parallel requests counted uncommitted rows | 8 parallel payments: only 2 flagged as rapid | Per-user advisory lock around scoring | `test_parallel_burst_is_fully_counted_by_the_velocity_rule` |
| 14 | Amount parsed with `Decimal` directly | `Infinity` → 500, `1e5` and Arabic-Indic digits accepted | ASCII pattern checked before conversion | `test_hostile_amounts_are_rejected_cleanly` (11 inputs) |
| 15 | Vite proxy appended to `X-Forwarded-For` | The browser could choose the IP the API records | The proxy overwrites the header with the socket address | verified with an echo server: `6.6.6.6` sent, `127.0.0.1` received |
| 16 | `PAYEE_HMAC_KEY` had a default in code | A demo key could silently reach a deployment | No default; payments return 503 until it is set | `test_payments_refused_without_hmac_key` |

| 17 | "Sent" totals counted held payments | Found in a live demo: one held ₹1.85 lakh attempt pushed every new-payee payment (even ₹250) to step-up for 24 hours, and the customer was told money was "sent" | Totals count completed payments only; held attempts still count for velocity | `test_held_payments_do_not_count_as_money_sent` (fails without the fix) |
| 18 | Behaviour model scored form-dependent features | Owner's own typing scored 0.98 after enrolling on the practice form | Model uses rhythm features only | `test_form_context_does_not_count_as_identity`; browser test: owner 0.05 |
| 19 | An allowed payment with anomalous typing was learned | An attacker whose payment slips through would teach the profile their rhythm | Samples with anomaly ≥ 0.3 are never learned | `test_anomalous_typing_is_never_learned_even_if_the_payment_is_allowed` |
| 20 | Schema DDL ran on every start-up | `ALTER TABLE ... IF NOT EXISTS` takes an exclusive lock even when nothing changes: concurrent start-ups deadlocked in-flight payments (flaky test, 2 of 6 runs); in production, a rolling restart | DDL only when the schema version is older, serialised with an advisory lock; same fix in the audit service | `test_startup_does_not_block_on_a_busy_payments_table` (fails without the fix); parallel tests 10/10 |
| 21 | "Signals were set by the demo operator" shown on every demo payment | The analyst view claimed injected signals when none were on | Shown only when a signal is actually on | `test_operator_flag_is_false_when_no_signal_is_on` |
| 22 | One person could pose as many volunteers | Fake "people" would make the model look better at telling people apart | Single-use invites issued by the operator | `test_invite_is_single_use_and_consent_is_required` |
| 23 | Study runs on a shared laptop | A participant code kept in the browser would hand the next volunteer someone else's session | Code held in memory only; "Finish" wipes it; browser test checks storage is empty | `study.e2e.mjs`: no participant code left in browser storage |
| 24 | Withdrawal vs an append-only audit log | A participant id in the hash-chained log could never be deleted | Audit events carry counts, never participant ids | `test_withdrawal_deletes_everything_and_the_audit_log_keeps_no_id` |
| 25 | Export could re-identify volunteers | Join order and clock times match "who sat at the laptop when" | Shuffled pseudonyms; sessions carry hours since the first session, not timestamps | `test_export_is_operator_only_pseudonymous_and_has_no_clock_times` |
| 26 | The server cannot see what was typed | A script could submit 6 keystrokes for a 24-character prompt | Key-press count must fit the prompt length (at least the length, at most 4× + 10); prompts in order | `test_pasted_too_short_or_implausible_samples_are_rejected`, `test_prompts_must_be_typed_in_order` |
| 27 | Ledger outage vs payments | Blocking every payment while the ledger is down, or letting an attacker who can knock it over pass silently | Fail-open with a 1 s ceiling; circuit breaker after 3 failures; one `LEDGER_DEGRADED` audit event per outage | `test_ledger_failure_is_fail_open_and_recorded`, `test_breaker_stops_waiting_on_a_dead_ledger_and_audits_once` |
| 28 | A buggy or compromised sidecar answers | A forged "clear", or a report about a different payee, would be believed | Strict validation: known statuses only, weights 0–1, every report must be for a hash we asked about, summary recomputed from the reports; anything else is "unavailable" | `test_validator_rejects_answers_that_do_not_add_up` |
| 29 | Network call inside the per-user lock | A slow ledger would hold the lock and stall every payment by that user | The ledger is asked before the lock is taken | `test_a_really_slow_ledger_costs_at_most_the_timeout` (real sockets, 3 s hang costs < 1.5 s) |
| 30 | Payment form as a ledger lookup tool | A mule operator could learn which accounts are flagged | One customer sentence for every kind of report (pending, disputed, confirmed); details only in the analyst view. **Still reveals "reported"**: a held payment is visible by design. Residual risk, accepted | `test_customer_sees_one_wording_for_every_kind_of_report` |
| 31 | Sidecar as an open ledger service | Anyone on the network could query the ledger as BankA | Not published on the host; `LEDGER_TOKEN` required with no default; only `/query-payee` and `/health`; hashes validated before Fabric sees them | `ledger-gateway/test/server.test.ts` |
| 32 | Honeypot poisoning across the consortium | One bank's sandbox capture alone flagging an innocent payee everywhere | Sandbox-only reports weigh 0 in the chaincode, and 0 weight adds 0 points in the API | `test_reports_that_weigh_nothing_add_nothing`, chaincode contract test |
| 33 | Confirmed mule paid automatically | If points were ever tuned down, a confirmed mule could fall below the step-up line | A confirmed report forces step-up regardless of score | `test_confirmed_mule_is_held_even_from_a_trusted_payee` |
| 34 | Gateway key file permissions | First version ran the gateway as root with all capabilities dropped; without `CAP_DAC_OVERRIDE` root cannot read another user's mode-600 key, so every lookup failed (found in the first live run). It also hid the reason as "ledger call failed" | Runs as the key owner (uid 1000), read-only mount and filesystem, no capabilities; every setup failure now names the file and cause, and is logged; the smoke script checks the owner | `fabric.test.ts`: unreadable key and permission denied (run as non-root), `server.test.ts`: unexpected error keeps its message and is logged |
| 35 | One peer's word | An evaluate reads one peer; a compromised BankA peer could hide a report | **Not fixed.** Module 3 can cross-check a second organisation's peer for high-value payments | — |
| 36 | A stolen analyst cookie releasing money | The queue is visible with the role, but every decision needs a fresh passkey check on that session (10 min); another session of the same analyst is not elevated | Elevation per session; user verification required | `test_deciding_needs_a_fresh_passkey_check`, `test_elevation_is_per_session`, `test_elevation_expires` |
| 37 | Analyst approves their own payment | Separation of duties | Own payments are hidden from the queue and refused by the API | `test_nobody_reviews_their_own_payment`, `ops.e2e.mjs` |
| 38 | Two analysts (or a double click) decide one payment | Money released and rejected at once | Payment row locked; second decision gets 409 | `test_a_payment_is_decided_once` |
| 39 | Granting yourself the analyst role | Role escalation | Only the operator token grants it; removing the role ends elevation everywhere | `test_only_the_operator_grants_the_role`, `test_removing_the_role_ends_elevation` |
| 40 | Ledger writes lost or duplicated | A filing lost when the ledger is down; a retry filing a second report | Outbox with a lease and backoff; every attempt first asks the ledger; our active report means "already ours"; another bank's means confirm, not duplicate | `test_a_ledger_outage_is_retried_with_backoff_then_failed_and_audited`, `test_our_own_active_report_means_nothing_to_write`, `test_another_banks_report_is_confirmed_not_duplicated`, `test_a_claimed_row_is_not_sent_twice` |
| 41 | Customer data on a shared ledger | Other banks (and the Regulator) read the ledger | The case record stays in our database; only its SHA-256 goes on the ledger as evidence | `test_reject_and_report_files_a_new_report_with_the_payees_hash` |
| 42 | A read credential that can write | A leaked read token filing reports | Separate `LEDGER_WRITE_TOKEN`; without it the write routes do not exist | `ledger-gateway/test/writes.test.ts` |
| 43 | An invalid transaction counted as filed | A commit rejected by the peers (e.g. a read conflict) | `CommitError` is checked first and retried, never reported as success | `fabric.test.ts`: transaction marked invalid |
| 44 | A coached victim answers "no call" | Scammers tell victims what to say | Answers can only make it stricter: observed coaching signals or a CONFIRMED ledger payee always leave it to an analyst | `test_answers_never_override_observed_coaching`, `test_a_confirmed_mule_payee_needs_an_analyst` |
| 45 | Retrying the step-up with different answers | The scammer on the line coaches a second try | One attempt per payment; a scam answer flags it to the top of the analyst queue | `test_one_attempt_only`, `test_flagged_step_ups_come_first_in_the_analyst_queue` |
| 46 | Telling an attacker they were caught | A takeover session that sees "blocked" tries elsewhere | Sandbox: the session sees "Allowed" and a falling fake balance; nothing moves; the real owner on their own session sees "Blocked: someone else was using your account" | `test_takeover_session_sees_success_but_nothing_moves` |
| 47 | A sandboxed session acting on real payments | Confirming or cancelling the owner's held payments from the attacker's session | Step-up and cancel answer 404 in a sandboxed session | `test_sandboxed_session_cannot_step_up_or_cancel_anything_real` |
| 48 | Honeypot captures poisoning the consortium | One bank's sandbox flagging innocent payees everywhere | Captures are filed as SANDBOX_CAPTURE, capped LOW and weight 0 by the chaincode; they only corroborate other banks' reports | `test_sandbox_captures_go_to_the_ledger_as_low_weight_reports`, chaincode contract test |
| 49 | Schema replay broke on newer rows (found in 3b) | The whole schema is replayed on upgrade; an older copy of a CHECK constraint failed on `sandboxed` rows and would have broken the next upgrade | One definition per constraint, with its final values | `test_replaying_the_schema_keeps_rows_of_every_status` (fails with the old copy) |
| 50 | Prompt injection through case data | A payee name, an analyst note or another bank's report could carry "ignore your instructions" | Source text is HTML-escaped inside `<source>` tags (it cannot close its tag or open a new source); the system prompt says source text is data; the copilot has no tools | `test_source_text_cannot_close_its_tag`, `test_model_mode_request_is_minimised_and_sources_stay_data` (fail without escaping) |
| 51 | A model answer that invents or mis-cites | Citations to sources that were never shown; claims with no source | Every `[n]` is checked against the sources given; bad ones are removed with a warning; uncited sentences are flagged; an answer with no valid citation is marked "unverified" | `test_model_citations_are_checked`, `test_an_uncited_model_answer_is_marked_unverified` |
| 52 | The copilot acting on a case | "Released the payment for you" | Read-only by construction: no tool calls, no write path; decisions still need the analyst's passkey | `test_copilot_cannot_change_anything` |
| 53 | Customer data sent to an outside model | The case is sent to the model provider | Minimised first: masked payee and customer, no identifiers, hashes, IPs or devices; extractive mode sends nothing out; `COPILOT_LLM=off` forces it | `test_model_mode_request_is_minimised_and_sources_stay_data` |
| 54 | Model outage | Analysts left without help | Falls back to extractive mode, with a visible warning | `test_model_failure_falls_back_to_extractive_visibly` |
| 55 | Unreviewable assistant | No record of what the copilot was shown or said | Every question, the source ids, the answer and the warnings are logged in `copilot_log`, plus a `COPILOT_QUERY` audit event; 20 questions a minute per analyst | `test_questions_are_logged_and_audited`, `test_rate_limit` |
| 56 | The Ledger page as a mule-checking service | "Is this payee reported?" answered for anyone | The payee check is analyst-only; customers see blocks but not transaction arguments (keyed hashes, report ids) | `test_payee_check_walks_the_payment_path_for_analysts_only`, `test_customers_do_not_see_transaction_arguments_analysts_do` |
| 57 | Showing a chain that is not really linked | A page that just prints hashes it was given proves nothing | The gateway recomputes every block's data hash from its transactions and its header hash (ASN.1, as Fabric does, checked against openssl); the API checks each block points at the previous one | `chain.test.ts` (openssl cross-check, tampered byte detected), `test_a_broken_link_is_reported` |
| 58 | One-click demo logins | Anyone who reaches the API can be any demo customer | `DEMO_LOGIN` is off by default and the `/demo` routes do not exist without it; demo accounts, sessions and money live in separate tables; the demo cookie is not a bank session | `test_off_by_default`, `test_demo_cookie_is_not_a_bank_session`, `test_the_scammer_cannot_be_logged_into` |
| 59 | Payment details on a shared ledger | Every bank (and the Regulator) could read every customer's payments | Details go in a private data collection per pair of banks, sent as transient data (never in a block); only a salted SHA-256 is on the channel; the chaincode checks the caller is in the payment before it even asks the peer | `payments.test.ts` (8), `test_each_bank_sees_only_what_its_peer_returns`, gateway: `recordPayment: details go as transient data` |
| 60 | One gateway holding every bank's key | Demo shortcut: a compromised gateway can act as any bank | Stated as demo-only; the gateway acts only as the org named per request, a payment can only be recorded by its sending bank (checked in the gateway and the chaincode); production = one gateway per bank with only its own key | `recordPayment: a bank cannot record a payment sent by another bank`, `only the sending bank can record a payment` |
| 61 | Trusting a name in a block | A forged signature, or a key with a bank's name that the bank never issued | Every client and endorser signature in a block is verified with the certificate's public key, and each certificate against that bank's CA; "unknown" is never shown as "yes" | `a forged endorsement is caught`, `a key that signs correctly but was not issued by the bank's CA is flagged` |
| 62 | A bank quietly editing its payment records | Database copy changed after the fact | The bank's copy is re-hashed and compared with the hash on the chain on every view; the demo's Tamper button shows the mismatch | `test_tampering_with_the_bank_database_copy_is_caught_by_the_chain` |

Still open: no connection pool (psycopg_pool), no cleanup job for expired challenges and sessions,
strict audit ordering only with one API instance, the drainer holds a transaction while it calls the
audit service, a failed sign-in does not burn its challenge, and registration still reveals taken usernames.

## Phase 2 · Module 2a: explainable risk scoring for payments

Every payment gets a score from 0 to 100, a band, and the reasons behind each point.

| Band | Score | Meaning (Module 3 implements the action) |
|---|---|---|
| allow | 0–39 | Goes through |
| step_up | 40+ | Passkey re-authentication, a warning, possibly a cooling-off delay |
| sandbox | 70+ **and** a takeover signal (SIM swap or failed integrity) **on a new device** | Fake balance, no real money moves, fraud ops alerted |

A coached customer (on a call, screen shared) can score 90 and still only get **step_up**: they are the
real customer on their own device, so showing them a fake balance would be wrong.

| Signal group | Signals | Source in this web demo |
|---|---|---|
| Transaction | untrusted payee, running total to one untrusted payee (splitting), total to untrusted payees in 24 h, amount vs your usual, very large amount, night time (IST), rapid payments | real, from your payment history |
| Telecom | payee mobile number's FRI category (also for mobile-number UPI IDs), recent SIM swap | FRI **mocked**; SIM swap **injected** |
| Device | new device, failed integrity check, synced passkey on a new device | synced flag real (from the passkey); others **injected** |
| Coaching | active call (with the running total to an untrusted payee), screen sharing, accessibility service | **injected** by the operator (a browser cannot read these) |
| Behaviour | typing and mouse rhythm compared with your own clean history; missing data after enrolment | real, from the browser (slice 2b) |
| Consortium | payee reported on the ledger | slice 2c |

**Payee trust.** A payee counts as trusted only after a completed payment of at least ₹500, made
**more than 24 hours ago** and **without coaching signals**. A ₹1 "verification" payment, or anything
sent while on a call, never makes a payee trusted.

**What the customer sees.** Band and plain-language reasons only: no score, no points, and no FRI
category (only "flagged by telecom fraud-risk signals"). Otherwise the payment form becomes a tool for
checking which mule numbers are flagged. The score, points and category appear only with
`SHOW_ANALYST_VIEW=1` (demo / fraud ops).

**Demo signals** are set by an operator (`/demo/sessions/{id}/signals`, `x-demo-operator-token`), never
by the session being scored.

Every payment needs an `Idempotency-Key` header: a retry with the same key returns the original decision
instead of paying twice; the same key with a different payment gets 409. Scoring is serialised per user
(Postgres advisory lock), so a parallel burst cannot slip past the velocity and running-total rules. Injected signals are recorded in the audit log (`DEMO_SIGNALS_SET`) and every
decision is recorded as `RISK_DECISION` (score, band, reason codes; never the payee identifier).

Privacy: payee identifiers are normalised (IFSC + account, lowercase UPI, +91 mobile) and stored only as
an HMAC with the consortium key, the same hash the ledger uses, plus a masked display string.

Client IP: `X-Forwarded-For` is honoured only when the request comes from a trusted proxy
(`TRUSTED_PROXIES`: loopback and Docker's private range); otherwise it is ignored, so it cannot be spoofed.
On a single laptop the "client" is still localhost; the fix matters once the app is deployed.

Tests: unit tests for normalisation, every rule and band, and client IP; API tests on Postgres; 29 red-team
tests (`api/tests/test_redteam.py`); and `web/e2e/payments.e2e.mjs` in real Chrome (takeover → sandbox,
coached → step-up, ₹1 test payment, FRI hidden from the customer, double-click, validation).

## Phase 2 · Module 2b: behaviour model (part 1)

The payment form records **timing only**: how long keys are held, the pause between keys, corrections,
paste, time to fill the form, the pause before pressing send, and mouse speed. Key identities are used
in the browser only to pair key-down with key-up; no key, character or text is sent or stored.

- **Profile:** the user's last 50 **clean** samples. A sample is clean only if the payment was allowed,
  had no coaching or takeover signals, **and its typing already matched the profile** (anomaly < 0.3).
  So an attacker's typing never trains the profile, even when one of their payments slips through.
- **Guided enrolment:** "Set up typing profile" asks for a **fresh passkey check** (Windows Hello), then
  5 practice samples typed by hand, within 10 minutes, in that session only. Without the passkey check,
  someone holding only a stolen session cookie could enrol their own rhythm as the victim's.
- **Model features: rhythm only** (key hold time and its variation, pause between keys and its
  variation, correction rate). Form time, the pause before submit and mouse speed are recorded but not
  scored: they depend on which form is filled, not on who fills it. With them included, the owner's own
  typing scored 0.98 on the payment form after enrolling on the practice form.
- **Model:** robust z-score per feature (median and MAD), from 5 clean samples.
- **Rule:** anomaly ≥ 0.3 adds 10 points, ≥ 0.5 adds 20. Behaviour never blocks a payment on its own.
- **Diagnostics:** the analyst view says, per payment, whether typing was captured and why it was or was
  not added to the profile.
- **Missing data is not a free pass:** once a profile exists, a payment with no usable typing data
  (all pasted, scripted, or a rejected payload) adds 10 points. Cost: users who paste everything pay it.
- **Crafted payloads:** out-of-range or non-numeric values are rejected, not clamped, and never learned.

### Evaluation: synthetic users only

`python api/scripts/eval_behaviour.py 60` (reproducible). Thresholds were chosen on seed 11; this report uses seed 7.

```
Synthetic evaluation: 60 users, 20 genuine + 20 impostor attempts each, seed 7

model              history    EER    at        anomaly >= 0.3              anomaly >= 0.5      
                                              genuine      impostor       genuine      impostor
robust-z                 5   4.9%  0.21          0.9%         84.5%          0.0%         53.8%
robust-z                10   5.3%  0.19          0.2%         82.4%          0.0%         52.5%
robust-z                19   4.7%  0.18          0.0%         81.9%          0.0%         52.0%
robust-z                40   3.8%  0.18          0.0%         83.3%          0.0%         51.4%
isolation-forest        20  11.5%  0.90         84.8%        100.0%         66.3%         99.5%
isolation-forest        40   8.5%  0.95         81.9%         99.8%         60.5%         99.8%

Thresholds 0.3 / 0.5 were chosen on a different seed (11) than this report (7).
SYNTHETIC DATA ONLY. Real-world error rates need the volunteer study.
```

How to read it:
- **The robust z-score is used, the Isolation Forest is not.** On this data the forest had about twice
  the equal error rate and was badly calibrated (it flagged about half of genuine attempts at 0.6).
  The synthetic users have independent, bell-shaped features, which favours the z-score; the forest's
  advantage (combinations of features) can only show up on real data, so it is kept for re-evaluation.
- **At the chosen thresholds**, under 1% of a user's own attempts are flagged at 0.3 (about 82–85% of
  other people's are), and none at 0.5 (about 51–54% of other people's are).
- **These are not real-world numbers.** Real typing is messier (fatigue, a new keyboard, a phone vs a
  laptop). Real error rates need real people: see the volunteer study below.

### Limits (stated, not solved)
- Client-side signals can be forged by an attacker who reads this code and scripts the browser. Banks
  harden collection SDKs; this demo does not.
- Five samples is a thin profile; early decisions are less reliable.
- The profile is per user across devices; typing on a phone and on a laptop will differ.

## Phase 2 · Module 2b part 2: volunteer typing study (real error rates)

Every behaviour number above comes from synthetic users. This part collects **real** typing from
consenting volunteers under a fixed protocol, and `api/scripts/eval_study.py` turns it into error rates
with honest confidence intervals.

**Protocol (fixed before any data is seen)**
- Everyone types the same 10 practice prompts (a UPI ID and an amount, like the payment form), so other
  volunteers' samples are fair impostor attempts on identical text.
- A session is 10 samples. Each volunteer does 2 sessions (3 at most), at least 4 hours apart.
- **Profile:** the first 5 samples of session 1 (the same as guided enrolment).
- **Same-sitting test:** the rest of session 1. Optimistic: same hour, same warm-up.
- **Later-session test:** sessions 2–3. This is the number that matters.
- **Impostors:** every sample of every other volunteer, scored against each profile.
- Rates are averaged **per person**, and the 95% intervals resample **people**, not attempts: one
  person's attempts are correlated, so resampling attempts would claim false precision.
- Thresholds stay at 0.3 / 0.5 (chosen on synthetic data). They are **not** re-tuned on the study data:
  tuning and reporting on the same data flatters the result.
- Fewer than 5 volunteers: no numbers. Fewer than 20: marked as a pilot.

**Privacy**
- Not linked to bank accounts. No name, email, IP address or browser is stored; only timing statistics.
- Invites are single use. The participant code is created at join, so whoever handed out the invite
  cannot link it to the data. Only hashes of both codes are stored.
- Withdrawal deletes every sample immediately. The audit log records operator actions and counts only.
- The export has shuffled pseudonyms (`p01`…) and "hours after the first session" instead of clock times.
- At the end of the project, everything is deleted with one operator call (below).
- Volunteers read the consent text and tick "I agree" before anything is recorded. For a class project
  this is informed consent, not an ethics-board approval; if the college has a process, use it.

### Running the study

The API port is bound to this machine only, so volunteers type on your laptop (which also keeps the
keyboard the same for everyone: differences come from the person, not the hardware).

```bash
TOKEN=demo-operator-token-change-me

# 1. Issue invite codes (one per volunteer; shown once)
curl -s -X POST localhost:8000/research/invites -H "x-demo-operator-token: $TOKEN" \
     -H 'content-type: application/json' -d '{"count": 10}'

# 2. Each volunteer opens http://localhost:5173/#/study, enters an invite, reads the consent,
#    writes down their participant code and types 10 samples. "Finish" before the next person.
#    4+ hours later (ideally the next day), they come back with their code for session 2.

# 3. Export and evaluate
curl -s localhost:8000/research/export -H "x-demo-operator-token: $TOKEN" > study.json
python3 api/scripts/eval_study.py study.json

# 4. When the project ends
curl -s -X POST localhost:8000/research/purge -H "x-demo-operator-token: $TOKEN" \
     -H 'content-type: application/json' -d '{"confirm": "DELETE ALL STUDY DATA"}'
```

The script reports, at each threshold, how often a volunteer's **own** attempts are flagged (same
sitting and later session), how often **other people** are missed, the equal error rate, and which
volunteers the model fails (more than 25% of their later attempts flagged). `study.json` is volunteer
data: do not commit it.

Tests: `api/tests/test_study.py` (16, API and database), `api/tests/test_study_eval.py` (9, the
evaluation maths, including a check that the fast EER matches a plain loop), and `web/e2e/study.e2e.mjs`
(12 checks in real Chrome: join, consent gate, a full session typed with real key events, the session gap,
resume, empty browser storage after "Finish", withdrawal).

### Results

No volunteer data yet. Until there is, the only behaviour numbers are the synthetic ones above, and they
must not be presented as real-world accuracy.

### Limits of the study
- **Zero-effort impostors only:** other volunteers type normally. Nobody watches the victim and tries
  to copy their rhythm, which a real attacker could; that would be missed more often.
- **One laptop:** real customers type on their own phones. Phone typing is a different study.
- **Small numbers:** a class can give 10–30 volunteers. Report the intervals, not just the percentages.
- **Same prompts:** short, practised text. Free typing in a real payment varies more.

### Resetting demo data

Payments, typing samples and operator signals can be cleared without deleting accounts or passkeys:

```bash
docker exec sentinel-db psql -U sentinel -d sentinel -c "TRUNCATE payments, behaviour_samples, behaviour_enrolment, session_signals CASCADE;"
```

This does not touch the volunteer study; study data is removed only by withdrawal or the purge call.

## Phase 2 · Module 2c: payments ask the consortium ledger

This is where the payment flow meets the blockchain. Every payment now looks its payee up on the
Fabric `fraud-intel` channel, and other banks' reports change the decision.

```
browser ──▶ risk API ──HTTP+token──▶ ledger-gateway ──gRPC/TLS, signed as BankA User1──▶ peer0.banka ──▶ queryPayee
```

- **`ledger-gateway/`** (Node, Fabric Gateway SDK): read-only when first built (writes were added in Module 3a). It can call exactly two chaincode
  functions, `queryPayee` and `ping`, both evaluations (nothing is ordered or written). It is not
  published on the host and needs `LEDGER_TOKEN`. Writes to the ledger come in Module 3, through the
  outbox, with two-bank endorsement.
- **`api/app/ledger.py`**: calls the sidecar with a 1 s ceiling, validates the answer, and keeps a
  circuit breaker. During a consortium key rotation it sends both hashes (current and previous key),
  which the chaincode already accepts.
- **Scoring** (`rules-v3`), from the weights the chaincode computes:

| Ledger says | Weight | Points | Result |
|---|---|---|---|
| Nothing about this payee | 0 | 0 | — |
| Sandbox capture only, or retracted / overturned | 0 | 0 | Recorded for the analyst, no points |
| Pending, one real bank | 0.25 | +10 | |
| Disputed after being confirmed | 0.5 | +20 | |
| **Confirmed** (two banks, not sandbox-only) | 1 | +50 | **Always held** (step-up), whatever the score |
| Ledger slow or down | — | 0 | Scored without it; analyst sees "unavailable"; audited once per outage |

The customer sees one sentence for any report ("Banks have received fraud reports about this payee");
the analyst view lists each report with its status, reporting bank, source, weight and report id.

### Run it

```bash
cd ~/sentinel
fablo up                         # or: fablo start
docker compose up -d --build     # builds ledger-gateway the first time
./scripts/ledger_smoke.sh        # API -> sidecar -> peer, live: clear, honeypot (0), pending (0.25), confirmed (1)
```

The smoke script prints a confirmed UPI ID. Pay it in the app: held, with the ledger report in the
analyst view. In a browser test:

```bash
cd web && LEDGER_UPI=<printed UPI ID> node e2e/ledger.e2e.mjs
```

Operator view of the bridge:

```bash
curl -s localhost:8000/ledger/status -H "x-demo-operator-token: demo-operator-token-change-me"
```

If `reachable` is false, `docker logs sentinel-ledger-gateway` and the `gateway.error` field say why
(missing crypto material names the path; "peer unreachable" means the port or Fablo).

### How it is tested

| Layer | What runs | What it proves |
|---|---|---|
| Chaincode ↔ API contract | `chaincode/fraudintel/test/contract.test.ts` writes/compares `contracts/queryPayee.json`; `api/tests/test_ledger.py` feeds every case through the API's validator | The API accepts the chaincode's real output, and a shape change fails a test on the chaincode side first |
| Sidecar ↔ Fabric | `ledger-gateway/test/fabric.test.ts`: the real `FabricLedger` against a fake peer speaking the Gateway gRPC protocol over TLS | Keys load from an MSP folder, TLS with the host-name override, right channel / chaincode / function / args, the proposal **signature verifies** against the identity's certificate, deadlines and outages reported as such, wrong TLS name refused |
| Sidecar HTTP | `ledger-gateway/test/server.test.ts` | Token, routes, input validation before Fabric, error mapping |
| API | `api/tests/test_ledger.py` (36) | Points per weight, the confirmed hold, one customer wording, key rotation, fail-open (timeout / 5xx / garbage), real-socket timeout, breaker and audit |
| Cross-process (run in development) | browser → API → sidecar process → fake TLS peer | The whole chain with real processes. With the peer killed, all 15 payment browser checks still pass and the breaker opens |
| Live Fabric | `scripts/ledger_smoke.sh` | The final check: needs your Fablo network |

First live run found row 34 (key permissions); fixed. **Run `ledger_smoke.sh` before demoing.** Two assumptions to check there: BankA's peer is published on port
7041, and Fablo created `User1@banka.example.com` (the script tells you if not, and what to set).

### Limits
- A query reads one peer (row 35).
- "Reported" is visible to whoever makes a payment (row 30).
- The ledger only knows what banks file. Module 3 adds filing from the fraud-ops dashboard.

### Live result (Fabric 2.5.16 via Fablo, WSL2, 16 Nov 2026)

`./scripts/ledger_smoke.sh`: 12/12 passed.

| Step | Ledger answer through the API | Lookup |
|---|---|---|
| Fresh payee | clear | 58 ms (first connection) |
| BankA sandbox capture only | PENDING, weight 0, severity capped to LOW | 41 ms |
| + BankB customer complaint | PENDING, weight 0.25 (+10 points) | 47 ms |
| + BankC analyst | CONFIRMED, weight 1 (+50, always held) | 41 ms |

## Phase 3 · Module 3a: fraud operations, and the app's first ledger writes

Held payments now go to a review queue. An analyst releases or rejects them, and can report the payee
to the consortium. That report is a **write to the Fabric ledger**, endorsed by two banks.

```
analyst (passkey-verified) ──▶ decision ──▶ payments row + ledger_outbox row (one transaction)
                                                  │
                         background drainer ──────┘──▶ ledger-gateway ──▶ reportMule / confirmReport
                                                                          (Gateway collects 2-bank endorsement)
```

- **Analysts** are ordinary passkey users given the `analyst` role by the operator. The **Fraud ops** tab
  shows held payments (oldest first) with the full reasons, the ledger result, and how many *other*
  customers tried the same payee in 7 days (itself a mule signal).
- **Every decision needs a fresh passkey check** on that session, valid 10 minutes.
- **Release** completes the payment (the money counts as sent, but the payee does not become trusted).
  **Reject** stops it. **Reject and report** also queues a ledger filing.
- **What gets written**, decided at send time from what the ledger already holds:

| Ledger already has | We write | Result |
|---|---|---|
| Nothing active | `reportMule` (source ANALYST, chosen severity) | new PENDING report, weight 0.25 |
| An active report by another bank | `confirmReport` on it | with two real banks: CONFIRMED |
| An active report by us | nothing | `already_ours` |

- **Evidence:** the case record (payment id, decision, note, reason codes, score, analyst, time) stays in
  our database; the ledger gets its SHA-256. The bank can later prove what a report was based on
  without putting customer data on a shared ledger.
- The customer's history shows "Released after review" or "Stopped after review".

### Run it

```bash
docker compose up -d --build                 # new: write token for the gateway and the API
./scripts/ops_smoke.sh                       # live Fabric writes: new report, already ours, confirm -> CONFIRMED
```

Make yourself an analyst (sign up in the app first):

```bash
curl -s -X POST localhost:8000/ops/analysts -H "x-demo-operator-token: demo-operator-token-change-me" \
     -H 'content-type: application/json' -d '{"username": "<your username>"}'
```

Reload the app: a **Fraud ops** tab appears. Use a second browser profile as the customer (an analyst
cannot review their own payments): send ₹60,000 to a new UPI ID, then review it as the analyst.

Browser tests (Vite running in another tab):

```bash
cd web && npm install && npx playwright install chromium   # once
npm run e2e                                                 # passkey, payments, behaviour, study, ops
LEDGER_UPI=<confirmed UPI from ledger_smoke.sh> npm run e2e:ledger
```

### How it is tested

| Layer | What | Proves |
|---|---|---|
| Gateway writes ↔ Fabric | `fabric.test.ts`: the real adapter against a fake peer implementing Endorse / Submit / CommitStatus over TLS | Arguments in chaincode order; proposal **and** transaction envelope signed by the identity's key; result read from the prepared transaction; an invalid commit is a retryable error; an endorsement refusal keeps its message |
| Gateway HTTP | `writes.test.ts` | Separate write token; read token gets 403; validation before Fabric; 422 for chaincode refusals |
| API | `test_ops.py` (27) | Roles, elevation, separation of duties, single decision, release/reject effects, the outbox: report / confirm / already ours / race / outage / refusal / lease |
| Browser | `ops.e2e.mjs` (two people, two passkeys) | Queue, passkey gate, reject + report with the filing reaching the ledger, release, customer's view, own payment hidden |
| Live Fabric | `scripts/ops_smoke.sh` | Writes with real two-bank endorsement: **8/8 live** (see below) |

### Not in 3a
- Disputing or retracting reports from the dashboard.

### Live result: Module 3a writes (Fabric 2.5.16 via Fablo, 16 Nov 2026)

`./scripts/ops_smoke.sh`: 8/8 passed. The Gateway gathered approvals from two banks on its own (no peers named by us).

| Step | Result |
|---|---|
| BankA files a new report through the outbox | committed, PENDING, weight 0.25 (~5.7 s queue-to-commit incl. the 3 s drainer interval) |
| Same payee filed again | `already_ours`, same report id, nothing written |
| BankB reports first, BankA's filing follows | BankA confirms it -> CONFIRMED, weight 1, two non-sandbox banks |

## Phase 3 · Module 3b: the customer's step-up, and the sandbox

**Step-up.** A held (step-up) payment can be confirmed by the customer: a fresh passkey check plus
three questions. Honest answers release it ("Confirmed by you"). "Someone on a call asked me" or "I was
promised a refund / prize / job, or told my account is at risk" keeps it held, shows a scam warning,
and puts it at the top of the analyst queue. Answers never override what was observed: coaching
signals during the payment, or a CONFIRMED mule on the ledger, always leave the decision to an analyst.
One attempt per payment. The customer can also cancel ("Cancelled by you").

**Sandbox.** A takeover-grade decision (SIM swap or failed integrity, on a new device, score ≥ 70)
sandboxes the **session**: from then on every payment from it is shown as "Allowed" and the session
sees its balance fall, but nothing is sent. Each payee it tries is filed to the ledger as a
`SANDBOX_CAPTURE` report (capped LOW, weight 0 on its own: it corroborates, it cannot flag a payee by
itself). The real owner, on their own session, sees the true balance and "Blocked: someone else was
using your account". Analysts see sandboxed sessions in Fraud ops and can end them.

Demo: in the operator console set "SIM changed: 2 h" and "New device", send ₹45,000: the result says
"Allowed", the analyst view says SANDBOX, the balance drops, and Fraud ops lists the session and the
sandbox capture filing.

Tests: `api/tests/test_stepup.py` (15) and `web/e2e/stepup.e2e.mjs` (18 checks: confirm, scam answer,
one attempt, cancel, sandbox illusion and fake balance, analyst queue order, sandbox capture filed,
ending the session signs the attacker out). The browser test found a bug the API tests could not: the
step-up box kept the previous payment's result when a second held payment came in (fixed by keying the
component to the payment).

## Phase 4 · Module 4: analyst copilot (retrieval-augmented, cited, read-only)

In Fraud ops, every held payment has **Ask the copilot about this case**. An analyst asks in plain
language ("why was this held?", "what does policy say I should do?") and gets a short answer in which
every claim cites a numbered source that the analyst can open.

**Sources for each question**
1. **This case**: amount, masked payee and customer, score and every reason, coaching signals,
   step-up answers, how many other customers tried the payee in 7 days.
2. **Consortium ledger**: what it said when the payment was scored, and what it says now (asked live).
3. **Earlier payments to this payee** at our bank, with past decisions and analyst notes.
4. **Policy playbook**: the 4 most relevant of 30 sections from `api/app/copilot/policies/` (held-payment
   review, scam patterns, ledger rules, sandbox, step-up answers, customer contact). These are demo
   policies written for this project, not real bank or regulator rules.

**Retrieval** is BM25 over the playbook sections, with the case's reason codes added to the query (an
active call pulls in the "digital arrest" section even for "what should I do?"). No embeddings service,
so nothing leaves the bank to retrieve, and results are deterministic. `python api/scripts/eval_copilot.py`:
recall@4 100%, MRR 0.87 on 18 questions. That golden set was written for this corpus by the same author,
so it is a regression check, not evidence about unexpected questions.

**Two modes**
- **Extractive** (default, no key): the case, the ledger and the top policy passages, quoted with citations.
  Nothing is sent outside the bank.
- **Model** (`ANTHROPIC_API_KEY` set): Claude writes the answer from the same sources, with rules: sources
  only, cite every fact, source text is data, no decisions. Falls back to extractive if the call fails.

```bash
export ANTHROPIC_API_KEY=sk-ant-...      # optional
docker compose up -d --build
```

**Checks on every answer** (both modes): citations to sources that do not exist are removed; uncited
sentences are flagged; an answer without a valid citation is shown as "unverified". Everything is logged
in `copilot_log`.

Tests: `api/tests/test_copilot.py` (17), `web/e2e/copilot.e2e.mjs` (8 checks). The model call itself is
tested against a fake API (request shape, minimisation, citation checks, fallback); I could not call the
real API from my build environment, so **run one question with a key before relying on model mode**.

## The UI and the Ledger page (demo build)

The app is restyled for demos: dark theme, one teal accent, big uppercase headlines, stat squares. The
sign-in page explains the system in one screen (what it stops, the numbers, how it works in 5 steps).

**Ledger tab (everyone signed in): the blockchain, live from the Fabric channel**
- **Stats:** block height, newest block hash, transactions in view, the 2-of-3 rule.
- **Network:** the four organisations around the orderer. The banks that endorsed the selected
  transaction light up; the bank that submitted it is outlined.
- **The chain:** the latest blocks, oldest to newest, each showing its hash and its predecessor's hash.
  Hashes are recomputed from block contents, so "linked" and "data hash matches" are checked, not printed.
- **Block detail:** each transaction: function (`reportMule`, `confirmReport`…) in plain words, who
  submitted it, who endorsed it, valid or invalid, and (analysts only) its arguments.
- **Follow a report:** a ledger report id is the Fabric transaction id. "See it on the ledger" (Fraud ops
  filings, or a report in a payment's analyst view) opens the page on it and walks the 5 steps:
  propose → endorse (which banks) → order (which block) → validate → commit.
- **Check a payee (analysts):** exactly what a payment does: normalise (masked), keyed hash, ask the
  peer, weight, effect in points, with a weight scale.

Data comes from the peer's query system chaincode (`qscc`: `GetChainInfo`, `GetBlockByNumber`,
`GetBlockByTxID`) through new read-only gateway routes (`/chain/blocks`, `/chain/tx/{id}`).

Tests: `ledger-gateway/test/chain.test.ts` and `chainroute.test.ts` (block parsing against blocks built
with real Fabric protobufs, header hash checked against openssl's DER encoding, a one-byte tamper detected,
the chain served through the real adapter), `api/tests/test_chainview.py` (7), and
`web/e2e/ledger-ui.e2e.mjs` (14 checks: an analyst's report becomes a block, the 5 steps light up, two
endorsers, links and data hashes verified, payee check, customers see no arguments). All 8 browser suites
pass on the new UI. The block views are tested against a development peer that keeps a real hash-linked
chain; **run the Ledger tab against live Fablo once** before the demo.

## The bank network demo (`#/demo`): three banks, private payments, public hashes, verified keys

Open `http://localhost:5173/#/demo`. One-click customers at Bank A, Bank B and Bank C (no password or
passkey: **demo only**, needs `DEMO_LOGIN=1`, which `docker-compose.yml` sets for local use).

**The story** (the page lists it):
1. Asha (Bank A) pays `quick.refund.rN@bankc`. The ledger knows nothing, so it goes through. She reports it:
   Bank A files `reportMule`, signed with **Bank A's** key → PENDING.
2. Bilal (Bank B) pays the same account. Bank B's lookup (as Bank B, on Bank B's peer) finds Bank A's report
   and warns him. He sends anyway and reports it: Bank B calls `confirmReport` with **its own** key → CONFIRMED.
3. Chitra (Bank C) tries. Bank C's lookup sees two banks' reports: **blocked**, no money moves.
"Reset the story" restores balances and picks a new scammer identifier. Nothing is deleted from the ledger.

**Every allowed payment is recorded on Fabric** (chaincode 0.2.0, `recordPayment`):
- The details (payer, payee, amount, names, a random salt) go to the endorsing peers as **transient data**,
  so they are never written into a block. The chaincode stores them in a **private data collection** that only
  the two banks hold: `pay_BankA_BankB`, `pay_BankA_BankC`, `pay_BankB_BankC` (declared in `fablo-config.json`).
- On the shared channel: who was involved, the collection name and the **SHA-256 of the details**.
- `getPayment` as each bank: the two banks in the payment get the details from their own peer; every other
  bank and the Regulator get the hash only. The ledger panel's "as Bank X" switch makes that query **as that
  bank** (its key, its peer), so the difference you see is Fabric's, not the UI's.
- **Tamper check:** each bank re-hashes its own database copy and compares it with the hash on the chain.
  "Tamper" edits the copy (amount x10); the panel shows the mismatch, while the peer's private copy still matches.

**Public and private keys, made visible:**
- *Keys* tab: each organisation's CA, client and peer certificates, key type (EC P-256) and public-key
  fingerprints, and whether each certificate was signed by its bank's CA. Private keys are never sent anywhere.
- *Blocks and signatures* tab (and the main Ledger page): for every transaction, the client's signature over
  the transaction and each endorsing peer's signature over its result are **verified with the public key in
  the signer's certificate**, and the certificate is checked against the bank's CA. Payment transactions show
  which private collection received data, and that only its hash is in the block.

**What changed underneath**
- Chaincode: `recordPayment`, `getPayment`, collections helper; version **0.2.0**.
- Gateway: `ORGS=BankA,BankB,BankC,Regulator` gives it one client per organisation (each with its own key,
  talking to its own peer on Fablo's ports 7041/7061/7081/7101); `org` on every route; `/record-payment`
  (transient data + endorsing organisations), `/payment/{id}?org=`, `/identities`; signature and CA checks in
  every parsed block; `@hyperledger/fabric-protos` is now a runtime dependency (it was only installed by luck).
- API: `app/demo.py` (schema v11 tables `demo_*`), `/demo/*` routes.
- Web: `#/demo` page (`Demo.tsx`), signature lines on the Ledger page (`Signatures.tsx`).

### Run it (this rebuilds the Fabric network: the ledger starts empty)
```bash
fablo validate                 # checks fablo-config.json, including the private data collections
fablo recreate                 # fresh network with chaincode 0.2.0 + collections (wipes the old ledger)
docker compose up -d --build   # API with DEMO_LOGIN=1, gateway with ORGS (restarts it on the new certificates)
./scripts/demo_smoke.sh        # live: report, confirm, block, private data per bank, signatures (16 checks)
./scripts/ledger_smoke.sh      # the earlier checks still pass on the new network
cd web && npm run dev          # then open http://localhost:5173/#/demo
```
If a peer is not on Fablo's usual port, set `PEER_ENDPOINT_BANKB` (etc.) on the gateway; check with
`docker ps --format '{{.Names}} {{.Ports}}' | grep peer0`.

### How it is tested
- Chaincode (`test/payments.test.ts`, 12): collections per pair, details only in the private store, members vs
  hash-only (Regulator included), the chaincode never asks a non-member peer, tamper detection, only the sender
  records, transient-only input, every field validated, the implicit collection for same-bank payments, and a
  canonical-JSON hash contract (`contracts/payment-hash.json`) that the API test checks too.
- Gateway (`network.test.ts`, 12; `chain.test.ts`, 10): each write signed by the named org; transient data and
  endorsing organisations reach the peer (real adapter over gRPC/TLS); Fablo's layout and ports; identities with
  no private key material; blocks with real ECDSA signatures from a test PKI (`test/fixtures/pki`, test-only
  keys): valid signatures, a forged endorsement, a key not issued by the bank's CA, private collections named.
- API (`test_demo.py`, 16): the full story, warnings, same-bank reports not self-confirming, fail-open with retry,
  per-bank views, the tamper check, reset, demo cookies are not bank sessions.
- Browser (`web/e2e/demo.e2e.mjs`, 19 checks): the story end to end, private vs hash-only rows, verified
  signatures and private-collection notes, keys, tamper and undo. Run against a dev network of four fake peers
  that execute the **real chaincode**; `scripts/demo_smoke.sh` is the live check on Fablo.

### Limits (stated)
- One gateway holds all four organisations' keys: fine for one laptop, wrong for real banks.
- Money moves in the API's database; the ledger holds fraud reports and payment receipts, not balances.
- Same-bank payments use Fabric's implicit collection with a second bank endorsing (2-of-3 policy). Not run
  live yet; the story never needs one, and a failure shows as "ledger record failed" with a retry.
- Fablo builds the collection definitions; their read/write flags are Fablo's defaults. The chaincode checks
  the caller itself, so access does not depend on those flags.

