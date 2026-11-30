# Signal Layer · web

Web version of **Signal Layer** (Android app `ch.kvc.signallayer`, by K Vibecoded).

Live: https://pxaxf.github.io/signal-layer/

- Radar in the "Sky lifted" style with **demo signals**: browsers are not allowed to scan Wi-Fi, Bluetooth, mobile cells or satellites. The Android app measures the real ones.
- Real compass heading on phones.
- Chat over **ultrasound** (17–20 kHz) in PUBLIC or PRIVATE (AES-128-CTR + HMAC-SHA256, key via PBKDF2) mode. Same format as the Android app, so app and website can message each other.
- Themes: LAYER, GLASS, DARK, OLED. Terminal start-up log with real browser checks in LAYER.
- One static file, no server, no tracking. Messages live only in the open tab.

## 1.0.23
- Map (MAP ▸ on the radar): GRID, HEAT and TRAIL views from your GPS position; optional STREET (© OpenStreetMap contributors) and SATELLITE (Sentinel-2 cloudless by EOX, s2maps.eu) tiles, loaded only when chosen.
- ALLOW ALL: one sheet asks for GPS, compass/motion, microphone and notifications.
- Themes: FRONTLINE, SYNC, PALE, CYBERPUNK.
- Android app download: `SignalLayer.apk` (ch.kvc.signallayer, K Vibecoded).

## 1.0.24
- LIGHT theme (light mode) in the app and on the web.

## 1.0.25
- App-to-app updates over Bluetooth LE (website build): SEND UPDATE › BLE APP offers the app for 3 minutes; nearby phones with 1.0.25+ download it, check checksum and developer signature, and open the Android installer.

## 1.0.26
- One SETTINGS tab (app and web) with sections MESSAGES · LOOK · MAP · ACCESS · APP; bottom bar is now RADAR · LIST · SWEEP · SETTINGS (web: RADAR · SETTINGS).

## 1.0.27
- Foldables and wide screens: two panes (radar left, list / settings / details right) with a gap at the fold; folding, unfolding and theme changes keep the chat.

## 1.0.28
- Background: OFF / LIGHT (Bluetooth only, no permanent notification) / FULL (all methods, silent notification required by Android).
- Smoother radar (heading smoothed per frame, fewer allocations); filter animations work from the first tap after a theme change.
- SMS send method (any distance; satellite texting where phone and carrier offer it) + paste-to-read on the web.
- PALE reworked (squared, moonlight-on-water backdrop); new 10th theme PHOSPHOR.
