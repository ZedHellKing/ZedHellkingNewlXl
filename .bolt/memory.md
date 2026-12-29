# Project memory

## Product intent & audience

- Telegram group bot with multi-account support; core feature is photo pinning via reply `تثبيت`.
- Additional commands: `قصف`, `كاتش`, `ماهوراغا`, `تغير جريدة`, `حذف كاتش`, plus `بانكاي`, `يوت`, `زيد`, `حالة`, `المؤقت`, `رد`, `السياجين` (exact behaviors mostly unverified).
- Primary user language: Arabic (commands in Arabic).
- Deployment target: Railway with a single shared port; multiple bot accounts run concurrently.

## Brand personality & voice

- Developer-facing status updates; concise, factual, no marketing tone.
- User communicates in Arabic; assistant responds in Arabic.
- README branding: fiery/fire aesthetic for the name "ZEDHELLKING" (see visual direction).

## Visual design & UX direction

- No direct UI; interaction via chat commands in Telegram groups.
- README (rewritten per user request): starts with a fire-themed animated GIF-style banner for name ZEDHELLKING — glowing, twinkling effect in fire red/orange/gold with rotating tagline text.
- README format: all explanations in English, commands listed in Arabic (table of Arabic command + English description).
- A removed section: the "نارية الدودة / fire worm" (🐍) name-crawl animation — deleted permanently at user request; do not reintroduce.
- README also covers multi-account usage, mention rule, Railway setup steps with env vars, and project structure.
- Core interaction: reply to a target photo with `تثبيت` to pin it.
- Mention-based command routing: user @mentions a specific bot account + command; only that account executes.
- Admin panel exists (referenced in code) for account management.

## Decisions, constraints & rationale

- Pins stored in memory only; cleared on disconnect; not restored on restart (avoid stale pins).
- Multi-account engine (`accounts-engine`) runs all accounts; each account has fully independent command state (own instances, no shared handler) — no cross-account interference even with 15 accounts in one group.
- Architecture: `accounts-engine.js` wires `contextFactory` and mention routing; `index.js` integrates both.
- Mention routing uses real mention detection via `Mentions` data + account ID (not text/name matching); mention portion stripped before command extraction.
- Dispatch rule: command without mention → all accounts execute; with @mention → only mentioned account executes.
- Tests: 4/4 passing; 11 core commands load.
- Known env issue: 3 commands (Bankai, السياجين, تثبيت) fail loading `ws3-fca/src/utils` due to incomplete dependency install in sandbox; also occurs in original — not a code bug.
- Build passes locally; dependency install blocked in sandbox.
- Bot cannot be started from assistant environment; user runs/restarts it. Auto-redeploy on Railway.

## Open questions & assumptions

- Resolved: isolation = per-account command state + mention-based routing.
- Assumption: pinning limited to photos (other media unverified); group context only (not DMs).
- Unknown: exact behavior of `قصف`, `كاتش`, `ماهوراغا`, `تغير جريدة`, `حذف كاتش`.
- Unknown: whether multiple concurrent pins per group are allowed.
- Unknown: bot framework/language (code referenced but not directly inspected).
- Unverified: pin behavior after restart (manual testing required by user).
- Open: admin panel URL/host-per-account question (not part of mention-routing work).
- Open: exact GIF animation implementation for the README banner (how it renders on GitHub — animated GIF asset vs. CSS/shield-style effects) may need user verification.