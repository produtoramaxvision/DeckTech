English | [Português (Brasil)](RELEASE_NOTES_v0.1.4.pt-BR.md)

# DeckTech v0.1.4

DeckTech v0.1.4 improves the Alexa (PRO) card and fixes details of the window, the phone camera (PRO) and the phone panel. The Alexa skill is still waiting for Amazon certification, so you cannot connect your Alexa account yet. No date is promised. Free DeckTech features stay free, with no account to create.

Updating from v0.1.3: install the new version on each computer and device you use. The license agreement did not change. If you update from v0.1.1 or an earlier version, accept it again on the computer and in the Android app. The paired computer tells the Android app when a new APK is ready; tap Update in the app to download and install it. The phone browser loads the refreshed pages from the computer.

NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video/)

## Fixed

- Alexa (PRO): with Alexa turned on and no action allowed yet, the card now shows the list, so the first action can be allowed. Before, it showed a service error.
- Alexa (PRO): after a request to turn recording or streaming on or off, DeckTech waits for OBS to confirm and answers with the real state.
- Alexa (PRO): the linking code always appears after you ask for it, and the card shows the real time of the last contact with the service.
- Phone panel in Spanish: the button that stops the live stream no longer cuts its text. It now says “Cortar vivo”.
- DeckTech window: the opening screen now appears while DeckTech is still finding the panel. If the window opens and nothing is drawn, DeckTech draws it again and writes it in the log.
- Phone camera (PRO): turning on manual light starts close to the brightness you were seeing. Before, the picture could go black on phones that do not report their sensitivity.
- Website keys: DeckTech never sends an address on your local network to Google to find its icon. The phone panel and the Mac app now follow the rule that the Windows window already had.
- Phone panel: the focus frame of the Manual link no longer covers its letters.

## Known issues

- Philips Hue has not been tested with a real bridge yet.
- Apple Shortcuts have not been tested on a real Mac or iPhone yet.
- Home Assistant and MQTT have not been tested on Home Assistant OS or Mosquitto yet.
- Exposed actions triggered from another device have not been tested on real devices.
- The phone camera sends video on a Windows computer only. It does not work on the Mac yet, and a browser or iPhone cannot send the camera. The panel still works.
- The DeckTech window on the computer does not show a live view of the phone camera; use OBS or another NDI® program on your network to watch the video.
- Production-switcher PRO cards have not been validated on every supported OS combination.
- Alexa: waiting for Amazon certification. The connection is not open to customers yet. No date is promised.
- A stuck PowerShell request on Windows can still take about 60 seconds to report a failure.

## Requirements

- Windows 10 or 11 (64-bit, x64, 10240 or later).
- macOS 14 or later.
- Android 5.0 or later for the APK. iPhone and other browser clients use the web panel.
- The computer and the phone must be on the same local network. PRO activation and checks need internet on the computer, or on another device used for the offline exchange.

## Installation and checksums

Download your platform's file from this release's assets and check `SHA256SUMS.txt` before installing. The DMG also has `DeckTech-macOS.dmg.sha256`.

The Windows installer is not code-signed, so SmartScreen may warn on first run. The installer and app properties identify Produtora MaxVision as the publisher. The macOS app is ad-hoc signed and not notarized. The Windows window follows your display language (Portuguese, English or Spanish); the phone panel supports Portuguese, English and Spanish. iPhone and browser connections use HTTP without encryption: use a trusted local network. The Android app uses HTTPS with the paired installation's certificate pinned.

The [README](https://github.com/produtoramaxvision/DeckTech/blob/main/README.md) explains first-run steps. For troubleshooting, see [SUPPORT](https://github.com/produtoramaxvision/DeckTech/blob/main/SUPPORT.md) and the [quick-start tutorial](https://decktech.com.br/tutorial-decktech) in Portuguese, English and Spanish.
