English | [Português (Brasil)](RELEASE_NOTES_v0.1.3.pt-BR.md)

# DeckTech v0.1.3

DeckTech v0.1.3 finishes the PRO activation by itself after you paste a license, and prepares the Alexa connection, which is waiting for Amazon certification. Free DeckTech features stay free, with no account to create.

Updating from v0.1.2: install the new version on each computer and device you use. The license agreement did not change. If you update from v0.1.1 or an earlier version, accept it again on the computer and in the Android app. The paired computer tells the Android app when a new APK is ready; tap Update in the app to download and install it. The phone browser loads the refreshed pages from the computer.

NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video/)

## Changed

- Alexa (PRO): this version carries the address of the DeckTech online service, and the Alexa card on the PRO page shows Under review by Amazon. The skill is waiting for Amazon certification, so you cannot connect your Alexa account yet. DeckTech contacts the service only after Alexa is turned on in that card. No date is promised.
- Alexa (PRO): the example on the card is now a command that fits this kind of skill, “Alexa, turn on Recording”.

## Fixed

- PRO: after you paste a license, DeckTech now finishes the activation by itself. Before, a computer could stay paused until you pressed Check now. The PRO page says PRO is on only when it is.
- Panel in a computer browser: clicking a tile with the mouse now works. Before, only touch and the keyboard opened tiles.
- Air conditioning (PRO): the minus and plus buttons now sit on each side of the temperature, and the running mode stands out.
- DeckTech window on Windows: website keys now show the site's icon, as on the phone, instead of a letter. Addresses on your own network keep the letter.
- vMix (PRO): vMix keys now show the vMix icon instead of a placeholder.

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
