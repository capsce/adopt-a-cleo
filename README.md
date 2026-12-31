# Adopt a Cleo
A little offline companion for your own device, from the Cleo Gris virtual atelier.

This standalone project is separate from Cleo Gris's public artist studio and physical canvas editions. Each adoption has private local progress and personal artwork. She paints, looks around, walks, reads, drinks coffee, eats and rests. No AI cloud service, account, subscription, payment, website credentials or commercial gallery connection is included.

## Downloads

[Download v0.1.0-beta.1 (Windows, Linux, Android and complete source)](https://github.com/capsce/adopt-a-cleo/releases/tag/v0.1.0-beta.1). For the full source use the specifically named [Adopt-a-Cleo-Source ZIP](https://github.com/capsce/adopt-a-cleo/releases/download/v0.1.0-beta.1/Adopt-a-Cleo-Source-v0.1.0-beta.1.zip), not the automatically generated GitHub documentation snapshot. The [checksum list](https://github.com/capsce/adopt-a-cleo/releases/download/v0.1.0-beta.1/SHA256SUMS.txt) verifies each released file.

## Current release status

Desktop is experimental development software, not a production-ready application. The exported Linux x86-64 executable passed automated/headless runtime tests, and the Windows x64 export has passed file-format checks. Native graphical validation of transparency, click-through, cursor, focus and tray remains pending on both. Windows is unsigned; do not disable OS or workplace security controls to launch it. Android is a separate signed preview APK; its build and signature are verified, but real-device installation and graphical validation are pending.

## Desktop build

1. Install Godot 4.8 and the corresponding official templates.
2. Open `desktop/project.godot`.
3. Play the project; for an ordinary-window run from terminal, pass `-- --ordinary-window`. The project includes Linux x64 and Windows x64 export presets using the installed Godot release templates, not a machine-specific path.
4. Use a new, isolated writable folder for any development QA. Do not point testing at an actual adoption. Never enable unsupported native overlays or bypass security warnings just to run the app.

## Local storage and controls

A portable executable stores its state beside itself in `Cleo Home/`, not in a cloud account. Keep the whole folder together and quit before moving or unplugging your drive. A writable folder is required; read-only drives are rejected. The local project includes Pause, Hide Pet, Show Canvas, and Save & Quit. Escape closes the painting region or, in the controls window, exits the app. The bounded painting region allows drawing only inside that region and saves transparent personal PNG artwork, not screenshots. On unverified desktop systems use the ordinary-window fallback.

The application does not request startup persistence, administrator access, a global mouse hook, screen capture or wallpaper changes. It does not transmit local adoption or painting files to Cleo Gris.

## Notices

The source and generated Cleo character art are shared for the project's public documentation and development. Public visibility alone is not a grant to use the Cleo Gris brand or resell artwork. Third-party Godot engine/dependency licenses are included in THIRD-PARTY-NOTICES.txt. No third-party paid artwork or music, website/commerce code, payment data or official numbered original art is bundled.

Official project details: https://cleogris.com/adopt/

## Android preview beta
The independent Android app runs on Android 8/API26 or later. The APK is signed
and its build and asset inventory are verified, but not tested on a physical phone.
It supports a separately authorized bounded floating companion and local drawing
in the regular app. See `android/README-ANDROID.md` within the complete source ZIP for installation/build instructions.
Private signing material and the Android SDK are intentionally excluded.
