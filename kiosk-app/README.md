# BRT Bulletin kiosk app (LG webOS)

Opens the BRT Bulletin (https://elwikeda-lgtm.github.io/brt-bulletin/) full-screen on an LG webOS TV.

- `lg-webos/` — app source (appinfo.json, index.html, icons)
- `gov.palau.brt.kiosk_1.0.1_all.ipk` — ready-to-install package

Install: TV in Developer Mode (Key Server ON) → webOS Dev Manager (username `prisoner`, TV IP, passphrase) → Apps → Install the .ipk.
On the TV: 8-second countdown, then the page opens. Press OK during the countdown to change the address.
Rebuild: `ares-package lg-webos` (from @webos-tools/cli).
Developer Mode expires — press Extend in the Developer Mode app every few weeks or the app is removed.
