English | [Português (Brasil)](RELEASE_NOTES_v0.1.2.pt-BR.md)

# DeckTech v0.1.2

DeckTech v0.1.2 lets you send a phone camera to OBS, control vMix and the air conditioning, and use Spanish across the product. Purchase stays open through Stripe checkout, with card or Pix, and free DeckTech features stay free, with no account to create.

Updating from v0.1.1: install the new version on each computer and device you use. Accept the license agreement again on the computer and in the Android app: clause 7.2 now says that Windows installs an update when you quit DeckTech from the tray menu. Until it is accepted on the computer, the server does not start and the phone cannot connect. The paired computer tells the Android app when a new APK is ready; tap Update in the app to download and install it. The phone browser loads the refreshed pages from the computer.

NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video/)

## Added

- Phone camera for NDI® (PRO): with PRO on a Windows computer, a paired phone that holds a PRO place can send live video (no audio) after you allow the request in the DeckTech window. Use the DeckTech Android app; a browser or iPhone cannot send the camera. The phone camera is not available on the Mac yet.
- Phone camera settings: on the phone you choose the camera, size and frame rate when offered, and adjust zoom, focus and light when the phone supports them. Your choices are remembered per lens, the torch always starts off, and if the camera you pick does not open, DeckTech returns to the previous camera that worked. The [manual](https://decktech.com.br/en/manual#pro-integrations-phone-camera) has the rest of the camera details.
- OBS and the phone camera: install the free NDI® Runtime and the free DistroAV add-on on the Windows computer so OBS can pick up the source. Other NDI® programs on the same network can use the source as well.
- vMix (PRO): connect to vMix on this computer or on the local network from the PRO card, using the address and port (default 8099). You can see the input list and pin inputs to deck keys, so a tap from the phone sends that input to vMix preview. This needs DeckTech PRO and vMix reachable on that network.
- Home Assistant air conditioning: tap the air-conditioning key to set the desired temperature and the mode, such as Cool or Heat. Quick taps become one request. This needs Home Assistant connected on the computer.
- Spanish (Español): you can use the website, the user manual, the help pages, the phone panel, the Windows window, the Mac window, the Android app, the PRO pages, the buyer e-mails and the license pages in Spanish. On Windows the window follows the display language when it is Portuguese, English or Spanish. On the Mac the language picker now lists Português, English and Español. The checkout checkbox and the license pages opened in Spanish also show Spanish text.
- Buying again after a withdrawal: within 7 days of receiving the license you can withdraw at https://decktech.com.br/arrependimento. A previous withdrawal does not block a later purchase from the same e-mail address. Confirmed fraud handling through disputes and early fraud warnings is unchanged.
- Clearer messages: when a connection or an action fails, the phone can show a sentence in your language instead of a short code.
- Blog: Spanish posts alongside Portuguese and English where the blog already existed.

## Security and privacy

The computer answers requests sent to its own address and refuses changes that another website tries to make through your browser. The access code still protects the panel. The camera starts only after someone allows it on the computer.

## Fixed

- Phone: update banners and update text now appear in Spanish.
- Phone: the sign-in screen and the update notice were hard to read because a frosted overlay sat on top of them. They now sit on a solid background.
- Phone: text on the OBS card, the recent-item badges, the sign-in field and the update banner was cut off or too faint. It now stays fully visible.
- Phone: when a connection or an action fails, the phone now shows every message the computer can send.
- Phone: pairing Philips Hue or Home Assistant is no longer undone by a late status read, and the card waits while you edit the credentials.
- Phone: if you closed the air-conditioning controls, a mode change you had already chosen could be lost. It now stays.
- Phone: DeckTech could save a Home Assistant access code that did not work. It now checks the code before replacing the saved one.
- Windows: keyboard focus outlines are visible again.
- Windows: the camera dialog background and the brand buttons were hard to see on the light theme. They now have stronger contrast.
- Windows: after you switched the light or dark theme, some buttons kept the old colors. They now show the new theme.
- Windows: the window, the tray and the startup text appear in Spanish when the display language is Spanish.
- Mac: the window appears in Spanish, and PRO pages opened in the browser keep Spanish.
- Mac: after an update, the menu-bar app starts and accepts its own local server again.
- Android: the app shows Spanish on the pages it loads from the computer.
- Website: the FAQ is easier to read on a wide screen and in the static reader.
- Website: the tutorial link to the Spanish manual was not written in Spanish. It now is.

## Known issues

- Philips Hue has not been tested with a real bridge yet.
- Apple Shortcuts have not been tested on a real Mac or iPhone yet.
- Home Assistant and MQTT have not been tested on Home Assistant OS or Mosquitto yet.
- Exposed actions triggered from another device have not been tested on real devices.
- The phone camera sends video on a Windows computer only. It does not work on the Mac yet, and a browser or iPhone cannot send the camera. The panel still works.
- The DeckTech window on the computer does not show a live view of the phone camera; use OBS or another NDI® program on your network to watch the video.
- Production-switcher PRO cards have not been validated on every supported OS combination.
- Alexa: not available in this version. Connecting needs the MaxVision online service, Amazon's skill certification and a later DeckTech update. No date is promised.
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
