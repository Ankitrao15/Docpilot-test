# DocPilot — Implementation Notes

## Summary of What Was Completed

### Part A — Customer Complaint Fixes (+ Automated Tests)
1. **Negative credits (`ravi@test.com` reaching `-1`):**
   - **Root cause:** `POST /api/tools/run` checked `user.credits < 0` instead of `user.credits <= 0`, allowing a user with `0` credits to run a tool and drop to `-1`. Additionally, the 300ms `processFile()` delay sat between `readDb()` and `writeDb()`, enabling concurrent requests to double-spend a user's last credit.
   - **Fix:** Changed check to `user.credits <= 0` and added `withDbLock()` in `server/src/db.js` to atomically validate and reserve/deduct 1 credit before `processFile()` (with automatic refund if processing throws).
2. **Expired plan still treated as unlimited (`neha@test.com`):**
   - **Root cause:** `isPlanActive()` in `server/src/plans.js` compared `user.planExpiresAt` (stored in **milliseconds**) against `Math.floor(Date.now() / 1000)` (**seconds**), which always evaluated to `true`.
   - **Fix:** Compared `user.planExpiresAt > now` in milliseconds (`now = Date.now()`).
3. **Duplicate payment webhooks double-crediting customers:**
   - **Root cause:** `POST /api/payments/webhook` had no idempotency check and no lock, so retried or concurrent deliveries of the same `payment.captured` event repeatedly added credits.
   - **Fix:** Wrapped webhook processing in `withDbLock()` and rejected duplicate fulfillment when `order.status === 'paid'` or `paymentId` is already recorded in `db.payments` (returning `200 { ok: true, duplicate: true }` so the gateway stops retrying).
4. **History page 1 showing oldest runs instead of newest:**
   - **Root cause:** `GET /api/jobs` used `all.slice(page * limit, page * limit + limit)` on a 1-indexed `page`, skipping the newest 10 jobs on `page=1`.
   - **Fix:** Changed offset to `(page - 1) * limit`.
5. **Credits not updating in UI after running a tool:**
   - **Root cause:** `web/src/Dashboard.tsx` ignored the `{ credits }` returned by `POST /api/tools/run` and never refreshed `me`.
   - **Fix:** Immediately updated `me.credits` from the `runTool` response, reloaded `loadJobs(1)` (resetting to page 1 so the newest run appears at top), and refreshed `loadMe()`.

### Part B — Referral Program (+ UI + Tests)
- Added `server/src/referral.js` using `crypto.randomInt` to generate unique 6-character `[A-Z0-9]` referral codes.
- Updated `server/src/seedData.js` and `server/src/db.js` (`ensureReferralCodes` on load) so **both newly seeded and pre-existing legacy users** automatically receive unique referral codes persisted to disk.
- `GET /api/me` returns `user.referralCode`.
- `POST /api/auth/signup` accepts optional referral codes via both `referralCode` (web) and `ref` (legacy Android app).
  - Valid code: new user gets `3 + 5 = 8` credits; referrer gets `+5` credits (up to a cap of **20** rewarded signups; from the 21st onward, only the new user gets `+5`).
  - Invalid/non-existent code: fails with `400 { error: "INVALID_REFERRAL_CODE" }` and creates no user.
  - One referral per user, strictly at signup.
- Updated `web/src/Dashboard.tsx` with a **Refer & earn** card displaying `me.referralCode` and a **Copy** button with visual feedback, and added a Sign-up mode with optional referral code input to `web/src/Login.tsx`.

### Part C — Security Review & Fixes
Detailed findings below. Fixed the most serious vulnerabilities while preserving all API response shapes expected by the web app.

### Part D & Part E
- Completed all 9 code review answers in `part-d-code-review/ANSWERS.md`.
- Completed the full production incident response in `part-e-incident/ANSWER.md`.

---

## Assumptions Made
- **Referral code input normalization:** Referral codes are trimmed and uppercased before lookup so accidental spaces or lowercase typing from users works smoothly. Empty strings (`""` or whitespace-only) are treated as "no referral code provided".
- **Both `referralCode` and `ref` sent together:** If a client sends both, non-empty `referralCode` takes precedence over `ref`.
- **Plan renewal stacking:** If a user already has an active plan and purchases another weekly/monthly plan, the new duration extends from their current `planExpiresAt` rather than forfeiting remaining days.
- **Public user shape:** Kept all fields used by the web app plus `referralCode`, and intentionally kept internal referral tracking fields (`referredBy`, `referralRewardCount`) out of `publicUser()`.
- **Local dev secrets:** Kept default test secrets for `NODE_ENV !== 'production'` so `npm run dev`, `npm test`, and `npm run pay` work out of the box, while failing fast at startup if `NODE_ENV === 'production'` without `AUTH_SECRET` and `WEBHOOK_SECRET`.

---

## Part C — Server Security Findings

| # | Vulnerability | Location | Exploit / Impact | Severity | Status |
|---|---|---|---|---|---|
| 1 | **Unsigned Base64 Auth Tokens (Account Takeover)** | `server/src/auth.js` (`issueToken`, `requireAuth`) | Token was just `base64(userId)`. Anyone could forge `Authorization: Bearer dV9hc2hh` (`u_asha`) and take over any user's account without a password. | **Critical** | **Fixed** (HMAC-SHA256 signed payload with expiry + `timingSafeEqual` verification) |
| 2 | **Webhook Signature Bypass & Timing Attack** | `server/src/app.js` (`POST /api/payments/webhook`) | `if (signature && signature !== expected)` skipped verification completely whenever the `x-signature` header was omitted! Anyone could grant themselves unlimited free credits/plans. Non-constant-time comparison also leaked timing info. | **Critical** | **Fixed** (require valid 64-hex `x-signature`, verify via `crypto.timingSafeEqual`) |
| 3 | **IDOR on File Details** | `server/src/app.js` (`GET /api/files/:id`) | Checked authentication but never checked `file.ownerId === req.userId`. Any logged-in user could enumerate `f_1001`, `f_1002`, ... and inspect other customers' private file metadata. | **High** | **Fixed** (filter by `f.ownerId === req.userId`, return `404 FILE_NOT_FOUND`) |
| 4 | **Credit Double-Spend Race Condition & Lost DB Updates** | `server/src/app.js` (`POST /api/tools/run`), `server/src/db.js` | No locking around read-modify-write across async I/O (`300ms` tool run). Parallel requests could reuse the same credit multiple times and overwrite concurrent payments/signups. | **High** | **Fixed** (serialized `withDbLock` mutex, atomic credit reservation + atomic temp-file rename persistence) |
| 5 | **Hardcoded Fallback Secrets** | `server/src/config.js` | Default `'whsec_test_123'` in repo; deploying to prod without env vars lets anyone forge webhooks or tokens. | **High** | **Fixed** (throw on startup in `NODE_ENV=production` if `WEBHOOK_SECRET` or `AUTH_SECRET` is unset) |
| 6 | **Missing Rate Limiting on Auth Endpoints** | `server/src/app.js` (`login`, `signup`) | Enables password brute-forcing, credential stuffing, referral spam, and CPU DoS against `scrypt`. | **Medium** | **Fixed** (added in-memory per-IP rate limiter with `429 TOO_MANY_REQUESTS` and `Retry-After`) |
| 7 | **Event-Loop Blocking `scryptSync` + `timingSafeEqual` Crash** | `server/src/auth.js` | Synchronous `scryptSync` blocked the single Node event loop on every auth request; malformed stored hash length would throw `RangeError` in `timingSafeEqual`. | **Medium** | **Fixed** (added async `scrypt` helpers for HTTP handlers + hex/length guard before `timingSafeEqual`) |
| 8 | **Input Type/Size Validation & Prototype Property Lookup** | `server/src/app.js` | Passing objects/arrays for `password`/`email` coerced via `String()` (e.g., `{}` → `"[object Object]"` passed length check); `PACKS[pack]` allowed prototype keys like `"toString"`; no explicit JSON body limit; missing null-user check in `/api/tools/run`; missing security headers (`X-Content-Type-Options`, `X-Frame-Options`, `x-powered-by`). | **Medium** | **Fixed** (strict string/email/length checks, `Object.prototype.hasOwnProperty`, body limits, `asyncHandler`, security headers) |
| 9 | **Token Stored in `localStorage`** | `web/src/api.ts` | Any XSS vulnerability can exfiltrate the bearer token from `localStorage`. | **Medium** | **Noted / Next step** (requires switching to `HttpOnly; Secure; SameSite=Lax` cookies + CSRF protection, which changes the API contract) |
| 10 | **Webhook Replay Window & Email Enumeration** | `server/src/app.js` | Webhook has no timestamp freshness check (mitigated for duplicate orders by idempotency); signup returns `EMAIL_TAKEN` allowing account existence checks. | **Low** | **Noted / Next step** (add webhook timestamp header validation when gateway supports it; evaluate UX vs privacy for `EMAIL_TAKEN`) |

---

## Part B — Referral Abuse Risks & Mitigations

1. **Self-referral & multi-account farming (disposable emails / Gmail `+alias`):**
   - *Abuse:* One person signs up 20 fake accounts (`user+1@gmail.com`, temp-mail domains) using their own code to harvest `+100` free credits on their main account (and `8` credits per throwaway account).
   - *Mitigations:* Require email or phone OTP verification before crediting referral bonuses; canonicalize Gmail dots/`+` aliases and block known disposable email domains; require a real qualifying action (e.g., first paid pack or verified phone) before releasing the referrer's `+5` reward.
2. **Automated bot signups:**
   - *Abuse:* Scripts mass-create accounts using a single referral code or chain-referrals (`A → B → C → ...`).
   - *Mitigations:* Rate-limit `/api/auth/signup` by IP and subnet, add CAPTCHA / Cloudflare Turnstile on signup, and cap referral chain rewards when accounts share IP/device fingerprints.
3. **Device / IP / emulator sharing (especially on Android):**
   - *Abuse:* Creating multiple accounts on the same phone/browser or Android emulator farm.
   - *Mitigations:* Track IP, User-Agent, and device identifier (Play Integrity API on Android); allow at most 1–2 referral rewards per device/household IP window and flag clusters for review.
4. **Immediate credit payout before real usage:**
   - *Abuse:* Because `+5` is granted instantly at signup, zero-effort throwaway accounts still generate immediate value for the referrer.
   - *Mitigations:* Put referrer bonus in a `pending` state and unlock it only after the invited user completes a meaningful action (verifies email/phone and runs their first legitimate file job or makes a ₹9 purchase).
5. **Credit expiration & ledger auditing:**
   - *Mitigations:* Store an immutable credit ledger (`signup_bonus`, `referral_referrer`, `referral_referee`, `purchase`, `tool_run`) instead of only mutating a balance integer, and optionally set an expiry (e.g., 30 days) on promotional referral credits.

---

## What Was Not Finished & Next Steps
- **Real database:** Migrate from `data/db.json` to PostgreSQL or SQLite with proper transactions, unique constraints (`email`, `referralCode`, `paymentId`), and row-level locking so the API can scale beyond a single Node process.
- **Distributed rate limiting:** Move the in-memory rate limiter to Redis so limits hold across multiple server instances and restarts.
- **Frontend tests:** Add Vitest + React Testing Library tests for `Dashboard.tsx` (instant credit update after `runTool`, referral code copy button) and `Login.tsx` (signup with referral code).
- **Cookie-based sessions & refresh tokens:** Replace `localStorage` bearer tokens with `HttpOnly` cookies, short-lived access tokens, and revocable refresh tokens (so logging out or password changes immediately invalidate old tokens).
- **Background worker for `processFile`:** Offload heavy PDF/OCR jobs to a queue (BullMQ / SQS) with async job status polling instead of holding HTTP requests open.
