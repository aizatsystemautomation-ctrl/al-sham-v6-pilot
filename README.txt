AL SHAM V6.0 — PHASE 6 ADMIN PORTAL (PILOT ONLY)
Crafted & Created by Sir Aizat

1. Run Phase6_Portal_SQL.txt and Phase6_Verify.txt in the SAME Supabase
   pilot project that has passed Phases 2–5. Those SQL files are separate
   downloads; DO NOT upload SQL or backups to the public repository.
2. Open config.js in a plain text editor. Replace the two PASTE placeholders
   with the project's public HTTPS URL and its publishable (sb_publishable_)
   key. A legacy anon key is also accepted. Never use service_role, sb_secret_,
   a database password, or admin credentials in any browser file.
3. Create a NEW repository named al-sham-v6-pilot (do not replace the live
   launcher). Upload index.html, style.css, app.js, config.js, logo.png and
   .nojekyll to its root. Keep them together. README is optional.
4. GitHub Settings > Pages > Deploy from a branch > main > /(root) > Save.
   Open the published HTTPS URL shown by GitHub. Use dummy data only.
5. Login with the confirmed email/password created in Phase 3. The portal
   checks al_sham_me and all RPCs check active admin status on the database.
6. Student Management > Add Student. Use STTEST01, current month, RM250 fee,
   RM0 registration, fake parent details (example.invalid). Do not use old
   intake dates unless testing deliberately generated historical invoices.
7. Main Dashboard > Prepare Current Billing, then search the dummy ID and
   Open / Pay. Record RM100, then RM200: remaining due RM0, credit RM50.
   Reload Main Dashboard to see allocations and actual cash received.
8. Test with a normal admin: no Admin Management, Activity History, Void or
   Refund. Super Admin can link a confirmed Auth UID and disable/enable a
   normal admin. Creating Auth users and resetting another user's password
   still require the Supabase Dashboard (or a future server-side admin API).
9. Test a reversal only on dummy transactions. Refund is limited to unused
   credit from the selected receipt. Void is a mistaken record correction.
10. If a payment response is lost, use Retry same request ID. Do not record
    a fresh payment unless history reconciliation shows it was not committed.
    Pending request is stored in sessionStorage for the current browser tab;
    closing the tab can lose it. Request ID appears in payment history.

Portal limitations: no Google Sheets sync worker, receipt sender, historical
migration, automatic month scheduler, invoice reconciliation or production
security/performance sign-off. Historical dashboard uses current allocations,
not historical as-of snapshots. Monthly completeness is for selected month;
previous unprepared bills can understate outstanding. Opening individual
finance prepares billing through current month. All data is dummy only.
No persistent auth session, no service worker/offline mode. Refresh requires
login. Public repository contains static source only; never commit data or
secrets. Use an approved production host before moving real student data.
