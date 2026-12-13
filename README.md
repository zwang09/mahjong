# Mahjong Connect — Capacitor Cloud Build Package

No Mac needed. Build on Codemagic (free macOS minutes), upload to TestFlight / App Store.

- **Bundle ID (appId):** `com.cahealths.mahjongconnect`  ← must match App Store Connect exactly
- **Game code:** `www/index.html` is the REAL exported game (96,203 bytes, self-contained, offline). Do not replace unless updating the game.
- **Icon:** `resources/icon-1024.png` (1024×1024, no alpha) — also copy at `icon-1024.png`

## 1. Upload to GitHub
1. Create a new private GitHub repo (e.g. `mahjong-connect`).
2. Upload ALL files in this folder to the repo root (capacitor.config.json, package.json, codemagic.yaml, www/, resources/).
   - Web upload: repo > Add file > Upload files > drag everything. Or `git init && git add . && git commit -m init && git push`.

## 2. App Store Connect — create app + IAPs (before first build)
1. appstoreconnect.apple.com > My Apps > + > New App: Platform iOS, Name **Mahjong Connect**, Bundle ID `com.cahealths.mahjongconnect` (register it first at developer.apple.com > Certificates, Identifiers & Profiles > Identifiers if not listed), SKU any unique string, Category Games.
2. Monetization > In-App Purchases > create each as **Consumable**, exact Product ID:

| Product ID | Reference name | Price | Type |
|---|---|---|---|
| `com.mahjongconnect.pack.starter` | Starter Pack | $0.99 | Consumable |
| `com.mahjongconnect.pack.value` | Value Pack | $2.99 | Consumable |
| `com.mahjongconnect.pack.mega` | Mega Pack | $4.99 | Consumable |

   Add localized display name/description + a review screenshot for each. Prices above are the USD tier to select.
3. Fill listing from `app-store-listing-pack.md` (subtitle, description, keywords, screenshots 6.7"/6.5", privacy policy URL — fill SUPPORT_EMAIL in privacy-policy.html and host it, e.g. on cahealths.com).
4. Sign Paid Apps agreement + banking/tax (Agreements, Tax, and Banking) or IAPs will not load.

## 3. Codemagic — connect + signing (one time)
1. codemagic.io > sign up with GitHub > Add application > select this repo > Capacitor / iOS.
2. Teams > Integrations > Developer Portal > App Store Connect: add API key (App Store Connect > Users and Access > Integrations > App Store Connect API > generate key with App Manager role; download .p8 once). Name the integration so `auth: integration` in codemagic.yaml finds it.
3. Create environment variable group **appstore** (codemagic.yaml references it) if your Codemagic setup uses manual vars instead of integration: APP_STORE_CONNECT_ISSUER_ID, APP_STORE_CONNECT_KEY_IDENTIFIER, APP_STORE_CONNECT_PRIVATE_KEY (.p8 contents), CERTIFICATE_PRIVATE_KEY (generate: `openssl genrsa 2048` — keep private, never commit).
   - With the App Store Connect integration connected, Codemagic can fetch/create distribution certificate + provisioning profile automatically (`fetch-signing-files --create` in codemagic.yaml). No manual certificate download needed.
4. Start build: workflow **ios-release**. It runs npm install, `npx cap add ios` (first time), sync, signing, builds IPA, publishes to TestFlight.

## 4. After build
1. TestFlight: install on iPhone, test game, haptics/share, and IAP with a Sandbox tester account (App Store Connect > Users and Access > Sandbox).
   - NOTE: web build has demo-payment fallback + StoreKit bridge stub. For real charges, a native StoreKit IAP plugin must be wired in the iOS shell and product IDs above must match. Until then purchases are demo/no-charge — do NOT submit claiming real IAP works without testing sandbox purchase end-to-end.
2. App Store Connect > select build > Submit for Review. Review notes: virtual coins only, no cash value, no gambling/wagering, offline, data stored locally only.

## Updating the game later
Replace `www/index.html` with new exported game HTML, commit/push, rerun Codemagic workflow. Build number auto-increments.

## Troubleshooting
- Signing error: Bundle ID mismatch between capacitor.config.json, App Store Connect, and Codemagic — all must be `com.cahealths.mahjongconnect`.
- IAP not found in app: product ID typo, Paid Apps agreement unsigned, or IAP not yet "Ready to Submit".
- White screen: www/index.html missing or webDir changed — keep `webDir: "www"`.
