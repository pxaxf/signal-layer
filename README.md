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

## 1.0.38 (app) · Web 1.0.40
- Languages: Auto, English, Deutsch, Français, Italiano, Español, Português, Nederlands, Polski, Türkçe, Русский, 日本語, 中文. Built-in dictionary (same file for app and website, no translation service). App: SETTINGS › LOOK › LANGUAGE (Auto follows the phone). Website: SETTINGS › LOOK and the first step of the setup guide (Auto follows the browser). Chat messages are never translated; long help texts may stay in English.
- Layouts adapt to longer words: tab bars, settings tabs and buttons shrink their text to fit.
- Calls, clearer: the app's CALL screen offers two choices (NEARBY · BLUETOOTH, no network / INTERNET · CODE, voice + video). Code fields accept pasted links and only enable JOIN with a full code. Waiting screen has COPY CODE and a waiting hint. After a call: a CALL ENDED screen with the duration, CALL AGAIN and BACK TO CALLS. The website CALL button shows the running call time.

## 1.0.37 (app) · Web 1.0.39
- Video calls on the website and in the app's code call: VIDEO CALL / JOIN WITH VIDEO, camera on/off and flip (front/back) during the call, your own picture small in the corner. Every call carries a video track from the start (a "CAMERA OFF" card), so the camera can switch at any time without reconnecting. Works app ↔ website, website ↔ website (code and no-server QR mode), app ↔ app. End-to-end encrypted. App asks for the camera only when you turn it on.
- Bluetooth LE calls stay voice-only (Bluetooth LE is too slow for video).

## 1.0.36 (app) · Web 1.0.38
- App and website call each other: the app has CALL › CODE CALL (APP + WEBSITE), the same 5-letter code call as the website (page shipped inside the app, run in a WebView; voice end-to-end encrypted). Website start → app joins and app start → website joins both work.
- Announced codes work both ways: "📞 CALL XXXXX" heard in the chat (app or website) offers a JOIN.
- Website call links open the app on Android (OPEN IN THE SIGNAL LAYER APP, signallayer://join/CODE).

## 1.0.35 (app) · Web 1.0.37
- App: call screen text no longer overflows on narrow screens (wrapping status, two-line footer, labels shrink to fit).
- Website calls with a 5-letter code: START A CALL shows a code (send the link or announce it nearby by ultrasound), the other side types it or taps the link. The free PeerJS server only introduces the two browsers (sees the code and IP addresses); voice is end-to-end encrypted, with PeerJS's free relay when networks block a direct path. The serverless QR/link swap stays under NO SERVER. Includes PeerJS (MIT).

## Web 1.0.36
- Voice calls in the browser: CALL next to PUBLIC. Direct WebRTC call between two browsers, connected without a server by swapping a code once (QR code scanned with the camera, or a link sent through any messenger; answer links opened on the same device reach the waiting tab by themselves). End-to-end encrypted (DTLS-SRTP), echo cancelling, mute, level meters. Optional STUN helper for calls across networks; off = same Wi-Fi only. Includes qrcode-generator (MIT, Kazuhiko Arase).

## 1.0.34 (app) · Web 1.0.35
- Voice calls over Bluetooth LE (Android 10+): CALL button next to PUBLIC/PRIVATE. One phone starts a call (LE L2CAP channel, announced in a connectable advertisement), others nearby get a chat post and join. Up to 5 people; the starter forwards voices, every phone mixes. 8 kHz IMA ADPCM, 20 ms frames, only sent while someone speaks, echo cancelling and noise suppression. PRIVATE mode: AES-CTR with the chat key. Mute, speaker/earpiece, hang up. Events in OPEN WORLD. Nothing recorded.

## 1.0.33 (app) · Web 1.0.34
- Faster, steadier Bluetooth LE scanning: every packet reported (aggressive matching, no batching), BLE signal strength filtered with a 1.5 s median plus time smoothing, more direction averaging, map distance points every 1 m or 3 s (48 kept per device), scan restarts itself if packets stop.
- Removed the full-volume sending: the app no longer changes the media volume, tones are back at their normal level (app and website).

## 1.0.32 (app) · Web 1.0.33
- Side chat OPEN WORLD · ENTRANCE: touch the frame of the chat box (left/right edge or its header) or swipe sideways to switch between the public chat and a live terminal.
- The terminal prints everything that comes in: received and sent messages, system posts, send results per method, signals appearing (+) and lost (-), scan totals, GPS fixes, compass turns, start-up checks, sound reception (start tone, decoded frames, broken frames). Memory only, wiped with the chat.

## 1.0.31 (app) · Web 1.0.32
- The ear is always on: app and website listen for ultrasound messages whenever they run and the microphone is allowed (website: the first tap wakes the audio, browsers require that).
- Sound messages go out at full strength: full-scale tones, three copies instead of two, and the app turns the media volume to maximum just for the message and back afterwards. With headphones or a Bluetooth speaker connected, the app keeps the volume and plays through the phone speaker instead.

## Web 1.0.31
- Website adapts to any screen shape: the radar fills the free space, the sky dome flattens on short screens, the message box and tabs always stay visible, header chips fit on one row, ring labels move onto the rings on narrow screens, and the layout reacts to browser bars, the keyboard, folding and rotating.

## 1.0.30
- First-run setup guide in the app: step by step through location, Bluetooth, Wi-Fi, microphone, background and installing, with live status and buttons that open the right system settings.
- "How to install + update" guide, setup guide reachable from Settings, deep link `signallayer://open`.
- Website: new step-by-step setup guide with live status, ALLOW buttons, browser-specific unblock paths (Chrome, Samsung Internet, Safari, Firefox, desktop), app download, OPEN THE APP and install help.

## 1.0.29 · verifying downloads
- Updates are only shared and installed when signed with K Vibecoded's certificate (pinned in the app); fakes are refused and deleted.
- `SignalLayer.apk` (1.0.29) SHA-256: `3596015bad697c782a8517a3ecff2c8d8dde3f0359351f5c9a170d3c827b4e9e`
- Signing certificate SHA-256: `0B:C5:43:E1:9F:1C:0A:08:97:62:FF:D4:0F:76:C5:A4:1F:DB:E8:62:BC:A5:91:5C:97:9A:16:21:1E:4F:F8:44`
