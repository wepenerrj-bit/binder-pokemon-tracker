BINDER – SECURED WEB APP PACKAGE

This package contains the original Pokémon Binder HTML app updated with:
- Firebase Email/Password sign-in (no public sign-up screen)
- Persistent sign-in session
- Sign-out button
- Client-side UID allowlist for the single authorised account
- PWA manifest and iPhone home-screen icons
- Existing Realtime Database paths /cards and /history retained

IMPORTANT DEPLOYMENT ORDER
1. Back up the Realtime Database (export JSON) before changing rules.
2. Deploy this updated app to an HTTPS host.
3. Test sign-in and confirm the collection loads while existing database rules are still in their current state.
4. Only then publish the restrictive Firebase Realtime Database rules shown below.
5. Test again, including sign-out and sign-in.

RECOMMENDED REALTIME DATABASE RULES FOR THIS SINGLE-USER APP
{
  "rules": {
    ".read": "auth != null && auth.uid === 'U23ztmDJlYMLS09VqkERfxpECtQ2'",
    ".write": "auth != null && auth.uid === 'U23ztmDJlYMLS09VqkERfxpECtQ2'"
  }
}

The rules above preserve the existing /cards and /history structure and restrict all reads/writes to the one Firebase UID. Check for any existing .validate or child rules before replacing the full ruleset. Do not leave public .read/.write rules in place after testing.

SECURITY NOTES
- The Firebase web config is client-side configuration, not a service-account secret.
- The app has no account registration UI; create/manage the one user in Firebase Authentication.
- Firebase Realtime Database rules are the actual server-side security boundary. The in-app UID check is an additional UI safeguard, not a replacement for rules.
- Your previously supplied rules allowed public read/write. Keep a database export backup and do not publish the restrictive rules until this updated app is deployed and tested, otherwise the old unauthenticated HTML will lose database access.
- Do not share service-account private keys.

HOSTING / INSTALL
Upload the contents of this folder to an HTTPS static host. Open the HTTPS URL in Safari on iPhone, then Share -> Add to Home Screen. Enable Open as Web App if prompted.

This app requires internet for Firebase and external card/price APIs. It intentionally does not implement offline data access.
