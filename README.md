# Gym Routine

A mobile-friendly, installable beginner gym routine for planning three workouts each week. The app includes push, pull, and legs/core workout days with exercise instructions and short video links.

## Features

- Three structured workout days
- Beginner-friendly sets, reps, and rest guidance
- Linked exercise demonstration videos
- Responsive layout for phones and desktop browsers
- Installable as an Android app
- Offline support through a progressive web app (PWA) service worker

## Project Files

- `index.html` - Main workout schedule
- `day1.html` - Push day
- `day2.html` - Pull day
- `day3.html` - Legs and core day
- `manifest.json` - PWA name, colors, icons, and launch settings
- `service-worker.js` - Offline caching
- `icons/` - Android/PWA app icons

## Run Locally

This project contains static HTML files, so it does not require a package manager or build step.

From the project directory, start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

Using `localhost` also allows browser PWA features and service workers to work during local development. Service workers require HTTPS or localhost, so do not open the app directly with a `file://` URL.

## Install on an Android Phone

The app can be installed like an app through Chrome or another Chromium-based Android browser.

### Option 1: Install from a deployed website

1. Host the project on HTTPS, such as GitHub Pages or another HTTPS web host.
2. Open the deployed website in Chrome on your Android phone.
3. Wait for the page to load completely.
4. Use the install prompt shown at the bottom of the screen, or tap the browser menu.
5. Choose **Install app**, **Install**, or **Add to Home screen**.
6. Confirm the installation.

The app will appear in the Android app drawer and can be opened in standalone mode.

### Option 2: Install while testing locally

1. Open the app on a desktop computer and start the local server:

   ```bash
   python3 -m http.server 8000
   ```

2. Connect the desktop and Android phone to the same Wi-Fi network.
3. Find the desktop's local IP address:

   - macOS: **System Settings > Wi-Fi > Details > TCP/IP**
   - Windows: run `ipconfig` and find the IPv4 address

4. Enter `http://<desktop-ip-address>:8000` in Chrome on the phone, replacing the placeholder with the desktop's IP address.
5. Open the Chrome menu and select **Add to Home screen** or **Install app**.

The local server must remain running while the app is installed and loaded. A public HTTPS deployment is recommended for reliable service-worker updates and installation.

## Updating the Installed App

The service worker checks for and caches app updates. Refresh the installed app after a new deployment and reopen it if needed. The cached version is named `gym-routine-v1` in `service-worker.js`; increment `CACHE_NAME` when changing cached files so existing installations receive a clean update.

## Deployment

This repository can be deployed as a static site by publishing the project root. The server must expose these files directly:

- `index.html`
- `manifest.json`
- `service-worker.js`
- `day1.html`, `day2.html`, and `day3.html`
- `icons/icon-192.png`
- `icons/icon-512.png`

Do not place the project inside a subfolder unless the hosting base URL and PWA paths are updated accordingly.

## Health Notice

This app is for personal education only. Use weights and repetitions appropriate for your ability, maintain controlled form, and consult a qualified professional if you have injuries or health concerns.
