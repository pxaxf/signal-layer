# Signal Layer · web

Web version of **Signal Layer** (Android app `ch.kvc.signallayer`, by K Vibecoded).

Live: https://pxaxf.github.io/signal-layer/

- Radar in the "Sky lifted" style with **demo signals**: browsers are not allowed to scan Wi-Fi, Bluetooth, mobile cells or satellites. The Android app measures the real ones.
- Real compass heading on phones.
- Chat over **ultrasound** (17–20 kHz) in PUBLIC or PRIVATE (AES-128-CTR + HMAC-SHA256, key via PBKDF2) mode. Same format as the Android app, so app and website can message each other.
- Themes: LAYER, GLASS, DARK, OLED. Terminal start-up log with real browser checks in LAYER.
- One static file, no server, no tracking. Messages live only in the open tab.
