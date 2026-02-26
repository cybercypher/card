# Vinay Malkani — Digital Business Card

Two free solutions for sharing your contact info via NFC, QR code, and Android home screen.

---

## Option 1: PWA (Progressive Web App) — Recommended, 5 min setup

Your business card as an installable app on your Android home screen. Works offline. One tap to open, show QR, or share contact.

### Deploy (free hosting)

**GitHub Pages (easiest):**

1. Create a new GitHub repo (e.g., `card`)
2. Upload all files from the `pwa/` folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/icon-192.png`
   - `icons/icon-512.png`
3. Go to repo Settings → Pages → Source: **main** branch → Save
4. Your card will be live at: `https://YOUR-USERNAME.github.io/card/`

**Netlify (drag & drop):**

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `pwa/` folder onto the page
3. Done — you'll get a URL like `https://random-name.netlify.app`
4. (Optional) Set a custom subdomain in site settings

### Install on Android

1. Open your card URL in **Chrome** on your phone
2. Chrome will show an "Add to Home Screen" banner (or tap ⋮ menu → "Install app")
3. Tap install — your card appears as a standalone app on your home screen
4. Opening it launches full-screen with no browser bar

### NFC Setup

1. Install **NFC Tools** (free on Play Store)
2. Open NFC Tools → Write → Add a record → URL
3. Paste your hosted card URL
4. Hold a writable NFC tag to your phone → Write
5. Anyone who taps the tag opens your card instantly

---

## Option 2: Google Wallet Pass — 15 min setup

Your business card lives directly inside Google Wallet alongside your payment cards and boarding passes.

### One-time Google Cloud setup (all free tier)

1. **Google Cloud Console** → [console.cloud.google.com](https://console.cloud.google.com)
   - Create a new project (e.g., "Business Card")
   - Go to **APIs & Services → Enable APIs** → search "Google Wallet API" → Enable

2. **Create Service Account**
   - Go to **IAM & Admin → Service Accounts** → Create
   - Name it anything (e.g., "wallet-pass")
   - Create a JSON key: click the account → Keys → Add Key → JSON
   - Download and save the `.json` file

3. **Wallet Issuer Account** → [pay.google.com/business/console](https://pay.google.com/business/console)
   - Sign up for a Google Wallet Issuer account (free)
   - Note your **Issuer ID** (shown in the console)
   - Go to **Users** → add your service account email as a user with "Developer" role

### Generate the pass

```bash
pip install google-auth PyJWT
python3 google_wallet_pass.py \
    --key-file /path/to/your-service-account-key.json \
    --issuer-id YOUR_ISSUER_ID
```

This outputs a `https://pay.google.com/gp/v/save/...` URL. Open it on your Android phone → tap Save → the card appears in Google Wallet.

### Sharing

- The save URL can be sent to anyone — they'll get a copy of your card in their Wallet
- You can also encode the save URL into a QR code or write it to an NFC tag

---

## File Overview

```
pwa/
├── index.html            ← Main business card (PWA-enabled)
├── manifest.json         ← PWA manifest (app name, icons, theme)
├── sw.js                 ← Service worker (offline support)
├── icons/
│   ├── icon.svg          ← Source icon
│   ├── icon-192.png      ← Android app icon
│   └── icon-512.png      ← Splash screen icon
├── google_wallet_pass.py ← Google Wallet pass generator
├── Vinay_Malkani.vcf     ← Standalone vCard file
└── README.md             ← This file
```

---

## Updating Your Info

Edit `index.html` — your contact details are in both the HTML (display) and the `vCardData` JavaScript variable (download file). Update both if changing info.

For Google Wallet, edit `CARD_INFO` at the top of `google_wallet_pass.py` and re-run.
