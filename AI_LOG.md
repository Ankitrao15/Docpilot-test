# AI Usage Log

## AI Tools Used
- **Gemini** — Used for codebase audit, debugging Part A/B/C, drafting test cases, reviewing Kotlin/Flutter code for Part D, and structuring the Part E incident write-up.

---

## Important Prompts Used
1. *"Audit `server/src/app.js`, `auth.js`, `db.js`, and `plans.js` against the 5 customer complaints in README.md and identify every root cause, including any concurrency edge cases."*
2. *"Review the entire `server/src/` folder for security vulnerabilities (authentication, authorization/IDOR, webhook verification, input validation, race conditions) and propose fixes that preserve existing API response shapes."*
3. *"Design the referral feature (Part B) supporting both `referralCode` and legacy Android `ref`, migrating existing users in `db.json` without losing data, enforcing the 20-reward referrer cap atomically, and adding comprehensive `node:test` coverage."*
4. *"Trace `RideRules.kt` and `listing_screen.dart` line by line for all four test cases in Part D Q2 and identify every runtime crash and real-device risk."*
5. *"Draft a practical, time-boxed production incident response for the Friday 7:40 PM Firestore rules outage in Part E, including immediate mitigation, verified rule fix, support/customer comms, and CI/emulator guardrails."*

---

## Places Where AI Was Wrong or Incomplete (and How I Caught It)

### 1. Kotlin Division-by-Zero Behavior in `RideRules.kt` (Part D, Q2c)
- **What went wrong:** On an initial pass over Q2(c) (`fare = "₹70"`, `pickup = "1 km"`, `drop = "0 km"`), the AI assumed `fare / drop` would throw an `ArithmeticException` (division by zero) and crash.
- **How I caught it:** Checked the types in `RideRules.kt`: `fare` is `Int` and `drop` is `Double`. In Kotlin/JVM, `Int / Double` promotes to IEEE-754 floating-point division (`70.0 / 0.0`), which does **not** throw — it returns `Double.POSITIVE_INFINITY`. Because `Double.POSITIVE_INFINITY >= 10.0` evaluates to `true`, `shouldAccept` actually returns **`true`** today (silently auto-accepting a broken `0 km` ride!). Corrected the answer and explicitly added `if (drop <= 0.0) return false` to the fixed code.

### 2. Switching `hashPassword` to Async Broke `seedData.js`
- **What went wrong:** While fixing the event-loop blocking `crypto.scryptSync` security finding in `server/src/auth.js`, the AI initially proposed replacing `hashPassword()` in-place with an `async` function.
- **How I caught it:** Traced all callers of `hashPassword` and noticed `server/src/seedData.js` calls `const pw = () => hashPassword('test1234')` synchronously inside `buildSeed()`, which is called synchronously in both `scripts/seed.mjs` and `test/api.test.js` (`JSON.stringify(buildSeed())`). Replacing it in-place would have stored `{}` (a serialized Promise) as `passwordHash` and broken every login! Fixed by keeping `hashPassword` / `verifyPassword` synchronous for seeding and adding `hashPasswordAsync` / `verifyPasswordAsync` specifically for the async HTTP auth routes.

### 3. Default Auth Rate Limiter Would Have Broken the 20-Referral Cap Test
- **What went wrong:** The first draft of the security rate limiter set a strict hardcoded limit of `10` requests per 15 minutes per IP on `/api/auth/signup`.
- **How I caught it:** Before finalizing `server/test/api.test.js`, counted the signup requests sent from `127.0.0.1` during the test suite: testing the 20-referrer-reward cap requires creating at least 22 accounts in quick succession, which would have triggered `429 TOO_MANY_REQUESTS` mid-test. Fixed by making rate-limit thresholds configurable via `createApp({ authRateLimit })` with sensible defaults and writing an isolated test with a low limit (`loginMax: 2`) to verify `429` behavior directly.
