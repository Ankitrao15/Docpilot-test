# Part E — Production Incident Response

## 1. Exact Root Cause
- The deployed Firestore security rules **replaced** the customer ownership check (`request.auth != null && resource.data.userId == request.auth.uid`) with `allow read: if isAdmin();` instead of **combining** both conditions with `||`.
- Regular users do not have `request.auth.token.admin == true`, so Firestore rejects their `bookings where userId == <uid>` listener with `PERMISSION_DENIED`.
- Because `allow create` was left intact, customer bookings and payments are still succeeding and being stored safely — users simply cannot read them back.

---

## 2. First 15 Minutes — Step-by-Step Action Plan

1. **Minute 0–2 — Verify the blast radius & live rules:**
   - Open Firebase Console → Firestore → Rules and confirm the active rules match the broken diff.
   - Confirm `allow create` is intact so no bookings/payments are being dropped.
2. **Minute 2–5 — Restore service immediately:**
   - **Option A (Fastest 10-second rollback if unsure):** Click **Restore** on the previous rules revision in Firebase Console → Firestore → Rules → Version History to immediately unblock all paying customers (admin panel briefly loses all-bookings read for a few minutes, which is far lower impact than paying users thinking their money vanished).
   - **Option B (Direct 1-line fix):** Update `allow read` to `isAdmin() || (request.auth != null && resource.data.userId == request.auth.uid)` (test in Rules Playground for 30 seconds) and publish immediately so **both** customers and admins work.
   - *(Best sequence: restore previous version immediately if needed, then verify and publish the combined rule within 2–3 minutes.)*
3. **Minute 5–9 — Verify live behavior (positive + negative checks):**
   - Log in as a **regular customer** and verify "My Bookings" loads without `PERMISSION_DENIED`.
   - Verify in Rules Playground that a regular user still **cannot** read another user's booking or run an unfiltered `bookings` query.
   - Log in to the **admin panel** and confirm admins can still view all bookings.
4. **Minute 9–12 — Communicate:**
   - Post an update to the WhatsApp support team confirming the fix is live, reassuring them no payments/bookings were lost, and giving them a ready-to-send customer reply.
   - Ping the teammate / engineering lead that production is recovered.
5. **Minute 12–15 — Sync source control & monitor:**
   - Commit and push the corrected `firestore.rules` to Git immediately so the next deploy does not re-introduce the bug.
   - Watch Firebase Rules Evaluation Monitor (`Denied` requests) and support messages for the next 20–30 minutes to confirm errors drop to baseline. Schedule a brief blameless postmortem for Monday.

---

## 3. Correct Firestore Rule

```javascript
function isAdmin() {
  return request.auth != null && request.auth.token.admin == true;
}

function isOwner(userId) {
  return request.auth != null && request.auth.uid == userId;
}

match /bookings/{bookingId} {
  allow read: if isAdmin() || isOwner(resource.data.userId);
  allow create: if isOwner(request.resource.data.userId);
  allow update, delete: if isAdmin();
}
```

**Why this works for both clients:**
- For regular users querying `bookings.where('userId', '==', auth.uid)`, Firestore statically verifies that every returned document satisfies `resource.data.userId == request.auth.uid` → **allowed**.
- For regular users attempting an unfiltered query or fetching another user's `bookingId` → **denied**.
- For admins (`request.auth.token.admin == true`), `isAdmin()` short-circuits to `true` for both single-doc reads and unfiltered list queries → **allowed**.

---

## 4. How to Confirm the Fix Worked
1. **Real user smoke test:** Open the mobile app with a normal (non-admin) account that has existing bookings and verify the "My Bookings" page renders properly with no `PERMISSION_DENIED` in logs.
2. **Admin panel check:** Open the admin dashboard as an admin user and confirm all bookings still load.
3. **Negative security test (Rules Playground / Emulator):** Confirm:
   - Unauthenticated `read` → denied.
   - User A reading User B's booking doc or querying without `where('userId', '==', uid)` → denied.
   - User A trying to `update` or `delete` a booking → denied.
4. **Telemetry check:** In Firebase Console → Firestore → Usage / Rules Monitor, verify the spike in `Denied` read evaluations drops sharply back to normal within minutes.
5. **Customer check-in:** Have support follow up with 2–3 customers who reported the issue to confirm their bookings are visible after refreshing/reopening the app.

---

## 5. Messages to Support Team & Customers

### Internal Message (to Support Team)
> **Update — Bookings issue FIXED (7:50 PM)**
> The issue causing "My bookings" to appear blank / show "Something went wrong" was caused by a permission rule update deployed at 7:05 PM. The fix is now live.
> - **All customer bookings and payments are 100% safe** — no data or money was lost.
> - Please ask affected users to close and reopen (or refresh) the app; their bookings will appear immediately.
> - If any customer still sees an error after reopening the app, escalate their user ID / phone number to me right away.

### Customer-Facing WhatsApp Reply Template
> Hi! Sorry for the trouble — we had a brief technical issue on our side that prevented bookings from displaying in the app. **Your payment and booking are completely safe.**
>
> The issue is now fixed. Please close and reopen the app once, and your booking will show up normally.
>
---

## 6. How to Prevent This From Happening Again (Process + Tools)

### Tools & Technical Safeguards
- **Separate Staging & Production Firebase projects:** All rule changes must be deployed and verified on staging first; never test on prod.
- **Automated Firestore Rules unit tests:** Add tests with `@firebase/rules-unit-testing` running against the Firebase Local Emulator covering the full access matrix (owner read, non-owner read denied, unfiltered non-admin read denied, admin read all, create/update/delete).
- **CI/CD-only production deploys + least-privilege IAM:** Revoke direct `firebase deploy` rights (`roles/firebaserules.admin`) for individual developer accounts on production. Deploy `firestore.rules` exclusively through GitHub Actions after PR approval and passing emulator tests.
- **Automated alerting:** Configure Cloud Monitoring / Crashlytics alerts on spikes in Firestore `PERMISSION_DENIED` errors so on-call is notified within 2 minutes instead of learning from 14 customer complaints 30 minutes later.

### Process Changes
- **Mandatory PR review (`CODEOWNERS`):** Treat `firestore.rules` like a database migration or auth change — requires a second engineer's review before merge.
- **No Friday evening production deploys:** Avoid non-emergency production changes late on Fridays / before weekends.
- **Post-deploy verification checklist:** After any auth/rules deploy, explicitly verify **both** the new behavior (admin panel) and existing critical paths (regular user bookings).
- **Blameless postmortem:** Hold a quick review on Monday to document the timeline, root cause, and assign owners/deadlines for the CI tests and IAM lockdown.
