# Tatkal Helper — Installable Mobile PWA

Ye ek **100% safe, offline-ready Progressive Web App (PWA)** hai jo Android aur iPhone dono par app icon ke saath Home Screen par install ho jata hai.

> **Important:** Ye automated bot nahi hai — koi IRCTC password, Aadhaar number, OTP ya UPI/card detail store nahi karta aur CAPTCHA bypass nahi karta. Ticket booking hamesha official [IRCTC](https://www.irctc.co.in/) app/website par hoti hai.

## Files
- `index.html` — Pura self-contained mobile app (zero external CDN, light/dark mode, audio/vibration alerts, IST timer, calculator, passengers, checklist).
- `manifest.webmanifest` — Home Screen app name, theme & icon configuration.
- `sw.js` — Offline caching service worker (`tatkal-helper-v1`).
- `icons/` — App icons (`192x192`, `512x512`, `maskable-512x512` PNG).

## Phone mein Kaise Install Karein

### Step 1: Free HTTPS Link par Upload karein (Service Worker & Install ke liye HTTPS zaroori hai)
Sabse aasaan 2 options:
1. **Netlify Drop (1 minute):** https://app.netlify.com/drop par jayein aur `tatkal-helper-pwa` folder (ya unzip karke) drag & drop kar dein. Aapko turant ek `https://...netlify.app` link mil jayega.
2. **GitHub Pages:** Ye files ek public GitHub repo mein upload karein → *Settings → Pages → Deploy from branch (main)*.

### Step 2: Mobile par Install karein
* **Android (Chrome):** Link kholein → in-app **Install App** button (ya menu `⋮` → *Add to Home screen / Install app*) tap karein.
* **iPhone (Safari):** Link kholein → **Share** icon → **Add to Home Screen** → **Add**.

Ek baar khulne ke baad ye **bina internet (offline)** bhi chalega!

## Local Testing (Computer par)
```bash
python3 -m http.server 8080 --directory /path/to/tatkal-helper-pwa
```
Phir browser mein `http://localhost:8080` kholein.
