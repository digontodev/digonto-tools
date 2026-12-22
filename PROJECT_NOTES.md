# PROJECT NOTES – Digonto Tools

Updated 22 Dec 2026. Context and rules: [CONTEXT.md](CONTEXT.md).

## Status
- Version in `digonto-app.json`: **5.3.6**
- Newest published release: **v5.3.3 (2026-12-19)**
- Builds: Linux amd64 + arm64 (.deb), Windows (.exe), macOS Intel + M chip (.dmg).
- Shipped in DigontoOS through the apt repo (digonto-os-update).

## Last changes
- 5.3.6 (22 Dec): Digonto OS themes reach every colour of the style sheets and the palette (work areas, fields, lines; other purples move to the theme's hue), not only the accents.
- 5.3.5 (22 Dec): liquid glass - shiny glass buttons, calm glass scroll bars with round arrow buttons, glass-ball window buttons; on Digonto OS the window glass, colours and the app's logo follow the theme (Dusk / Night Sky) and the program restarts itself in the new theme (not while there are unsaved changes)
- 5.3.4 (22 Dec): macOS: no more dark square corners (no own shadow ring there, macOS draws the shadow); the same 3-row dotted resize corner in every program; dialogs can never crash the glass painting
- 5.3.4 (22 Dec): closing the window always ends the program on macOS (exit timer in a thread, set before saving; the AI helper is stopped too)
- 5.3.3 (19 Dec): Digonto Logo removed from the shared help texts (Logo was dropped; it lives inside Vector)
- 5.3.2 (19 Dec): faster – no Python filter on every event any more (menus, dialogs and drop-downs are set up once through the style; the resize arrow filter only while the arrow shows), same look
- **5.3.0 (in PR):** Linux fixes. adb: download with curl/wget or the system certificates (the packaged app could
  not verify Google's site), ARM Linux and any failure fall back to the system's `adb` package (asks the password once).
  AI: the Linux .deb (DigontoOS) had no AI files, so Install AI could never work; the release now also publishes
  `digonto-ai-linux-x86_64.zip` / `-arm64.zip` (+ .sha256) and Install AI downloads it once, checks SHA-256, then works offline.
- f81c6d0 Release 5.2.7: glass rim on windows (4 px, 2 px on small ones), menus and dialogs in our glass
- 346d355 Release 5.2.6: no black square around the window, scroll bars 22 px clear of the corners
- 4ceb26a Release 5.2.5: scroll bars clear of the rounded corners
- 53949d3 Release 5.2.4: resize arrow only on the border, blur off by default
- d2523ba Release 5.2.3

## Open
- **Every button must work** – full check of all buttons, menus and dialogs (this is the next job in the apps chat).
- Store screenshots: 1 in `assets/screenshots/` – add up to 4.
- Real menus in the DigontoOS top bar (global menu) for this app, like macOS.

## Next steps
1. Button/menu check and fixes (apps chat), then release with a higher version.
3. Keep `digonto_ui.py` / `digonto_frame.py` in step with the other apps.

## Where work happens
Razaur works in 3 chats of the Claude project "Digonto": **DigontoOS and PC**, **apps** (this repo's changes), and one more.
Project docs: `claude/digonto-apps-handoff.md`, `claude/digonto-next-chat-2026-12-16.md`.
