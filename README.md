<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/decktech-logo-dark.webp 1x, assets/decktech-logo-dark@2x.webp 2x">
    <source media="(prefers-color-scheme: light)" srcset="assets/decktech-logo-light.webp 1x, assets/decktech-logo-light@2x.webp 2x">
    <img src="assets/decktech-logo-light.webp" width="180" alt="DeckTech">
  </picture>
</p>

<h1 align="center">DeckTech</h1>

<p align="center"><strong>English</strong> | <a href="README.pt-BR.md">Português (Brasil)</a> | <a href="README.es.md">Español</a> | <a href="README.ru.md">Русский</a> | <a href="README.zh-CN.md">简体中文</a></p>

DeckTech turns a Mac or Windows PC into the host for a remote app dock. It provides 40 buttons across 5 pages (8 buttons per page) to launch and switch apps on your computer. The application starts a local Node.js server and provides its interface to devices on the same network through the Android APK, an iPhone PWA, or a browser.
With DeckTech PRO, your phone also controls your home through Home Assistant and Philips Hue, sends the phone camera as an NDI® video source to OBS and other programs on your LAN from a Windows computer with the free NDI® Runtime installed (video only, no audio; use the Android app; not available on Mac or iPhone), and switches vMix inputs to preview from deck keys after you connect vMix on the PRO page. NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video/)

This guide covers DeckTech v0.1.3. The [DeckTech Manual](MANUAL.md) explains the panel, OBS, PRO and every gesture and action.

This public repository contains only documentation, community support, and official releases. DeckTech is proprietary software and its source code is not published.

Responsible party and licensor: Produtora MaxVision, São Paulo/Brasil.

> **Interface languages.** The phone deck (browser PWA and the Android app's WebView) uses Portuguese (Brazil) when the device language starts with `pt`, Spanish when it starts with `es`, and English otherwise. On Windows, the host UI follows your display language (Portuguese, English, or Spanish) and has no in-app language picker. On macOS, the host has a language picker (Português/English/Español). This guide uses the English names of buttons and menus.

## Downloads

| Platform | Direct download |
|---|---|
| Windows 10 or 11 (64-bit, x64, build 10240 or later) | [`DeckTech-Setup.exe`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/DeckTech-Setup.exe) |
| Android 5.0+ | [`decktech.apk`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/decktech.apk) |
| macOS 14+ | [`DeckTech-macOS.dmg`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/DeckTech-macOS.dmg) |

You can also review the [latest release](https://github.com/produtoramaxvision/DeckTech/releases/latest) and [`SHA256SUMS.txt`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/SHA256SUMS.txt). Never install a Debug APK or files received through unofficial channels.

## Install with an AI agent

Paste the prompt below into your coding or desktop agent to install DeckTech and learn how to use it.
The agent must ask before changes and leave passwords and security confirmations to you.

```text
Help me install and set up DeckTech. Respond in my language and ask before each step that changes my system. Detect my OS: Windows 10/11, 64-bit x64, build 10240 or later, or macOS 14 or later; stop if unsupported. Read the README and manual from the official produtoramaxvision/DeckTech GitHub repository, and follow their documented installation steps without inventing command flags. Download release files ONLY from https://github.com/produtoramaxvision/DeckTech/releases/latest: DeckTech-Setup.exe for Windows, DeckTech-macOS.dmg for macOS, decktech.apk only if I want Android, SHA256SUMS.txt, and optionally DeckTech-macOS.dmg.sha256. Verify each artifact's SHA-256 against SHA256SUMS.txt BEFORE running or opening it; stop if a checksum is missing or differs. On Windows, run the installer; if SmartScreen appears, let me confirm the official source and matching hash and select More info / Run anyway only if I accept the risk. On macOS, open the DMG and drag DeckTech to Applications; let me Control-click DeckTech, choose Open and confirm; if Gatekeeper blocks it, try once and use System Settings > Privacy & Security > Security > Open Anyway. Never ask for, receive or type passwords; never disable security software or run as administrator beyond what the installer itself asks. Leave password entry and security confirmations to me. Guide first use in order: open DeckTech, let me read and accept the licence, pair my phone using the QR code / six-digit access code on the same Wi-Fi, pin my first apps, optionally connect OBS with me entering its password privately, optionally activate PRO with me entering my licence privately, and show me the manual in the same repository. Explain each step and stop for my approval before changes.
```

## Installation and first run

### Windows

1. Download and run `DeckTech-Setup.exe`.
2. The current installer is unsigned. If Microsoft Defender SmartScreen appears, confirm that the file came from this repository and that its SHA-256 matches; select **More info** and **Run anyway** only if you accept the risk.
3. On first launch, DeckTech shows the license agreement (EULA): tick the agreement checkbox to enable **Accept and start**, or choose **Decline and quit** to close the app. Declining is not remembered: the agreement is shown again on the next launch, and the app stays installed until you remove it in **Settings > Apps**.
4. DeckTech requires Windows 10 or 11 (64-bit, x64, build 10240 or later); the installer refuses earlier versions and 32-bit Windows. The host UI on Windows follows your display language (Portuguese, English, or Spanish): its **Connect** tab shows the local address and the six-digit access code — an address only shows up here if the computer is on a local network (Wi-Fi or Ethernet), not just a VPN.

### macOS

1. Download `DeckTech-macOS.dmg`, open it, and drag DeckTech to **Applications**.
2. The app is ad-hoc signed and not notarized. Control-click **DeckTech**, choose **Open**, and confirm. If Gatekeeper blocks it, try once and use **System Settings > Privacy & Security > Security > Open Anyway**.
3. On first launch, accept the license agreement (EULA) shown before the main window.
4. Open the **Connect** tab to see the local address and six-digit access code. Unlike Windows, the macOS app has a language picker (Português/English/Español) in that same tab, and its labels follow whichever language you choose there.

### Android

1. Download `decktech.apk` from this repository and allow installation from the browser when Android asks.
2. On first launch, accept the license agreement (EULA) shown in the app.
3. On a Windows or macOS host, open **Connect > Android app** and scan the QR code with the phone camera. The APK then trusts only that computer's HTTPS certificate. The computer and phone must be on the same local network (LAN) or the same Tailscale; a pairing link pointing anywhere else is rejected for security (see [Troubleshooting in SUPPORT.md](SUPPORT.md#troubleshooting)).
4. When the app finds the computer through automatic discovery, it shows a 16-character security code (`XXXX-XXXX-XXXX-XXXX`). Confirm only if it matches, character for character, the **Security code** on the host's **Connect** tab.
5. Enter the six-digit access code. If the computer's certificate changes, the app asks you to confirm again. If you open the pairing link outside the app (through the camera, a browser, or another app), DeckTech asks for an extra confirmation before connecting (the one exception is a link identical to the connection the app already has saved) — only confirm if you are the one who just opened or scanned the link.

### iPhone, iPad, and browsers

1. On the host, open **Connect > Browser**.
2. Scan or enter the local HTTP URL in Safari or another browser.
3. Enter the six-digit access code. In Safari, use **Share > Add to Home Screen** to install the PWA.

The browser connection uses HTTP on the local network. Use the PWA only on a trusted LAN: the access code controls access, but HTTP cannot prevent another network participant from observing or changing traffic. On Android, always prefer the pinned HTTPS flow in the **Android app** QR.

## OBS Studio

The **OBS Commander** drawer can switch scenes, start and stop recording and streaming, and pin scenes to the dock using the star beside each scene. Run OBS on the same computer that hosts DeckTech.

1. In OBS, open **Tools › WebSocket Server Settings**.
2. Tick **Enable WebSocket server** and use **Server Port: 4455**.
3. Keep **Enable Authentication** ticked and click **Apply**. OBS only saves the setting then.
4. Click **Show Connect Info** and copy the password.
5. On the phone, paste it into DeckTech's OBS drawer and tap **Save and connect**.

DeckTech also connects when OBS authentication is disabled, but we recommend leaving it enabled. The saved password stays only on the host computer in `.obs-password`; it is never returned to the phone in API responses or the WebSocket feed. If you enter it on the phone, it is sent to the host when saving; prefer Android with HTTPS for this setup. The file uses an owner-only ACL on Windows and `0600` permissions on macOS; DeckTech reapplies this protection at startup. ACL failures are logged, and an administrator can reclaim access to the file.

If connection fails, check that OBS is open and its WebSocket server is enabled. For a **wrong password**, copy the current password from OBS again and save it. If the port differs from **4455**, change it in OBS settings. No firewall rule is needed for the DeckTech–OBS connection: it stays local at `127.0.0.1` on the same computer (this does not change the network requirements between the phone and DeckTech).

## Verify checksums

Download the artifact and `SHA256SUMS.txt` to the same folder, then compare the file hash with its line:

```powershell
certutil -hashfile DeckTech-Setup.exe SHA256
```

```sh
shasum -a 256 DeckTech-macOS.dmg
sha256sum decktech.apk
```

[`DeckTech-macOS.dmg.sha256`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/DeckTech-macOS.dmg.sha256) also verifies the DMG specifically.

## Terms, privacy, and third-party components

- [End User License Agreement (EULA), Portuguese](EULA.md): the legally binding version; the English text is [EULA.en.md](EULA.en.md), a courtesy translation. The Windows first-launch screen shows both texts (English first unless your system language is Portuguese); if the two differ, the Portuguese text prevails.
- [Privacy Notice](PRIVACY.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [License for this documentation](LICENSE)

The binaries are downloaded at no cost, are proprietary and are licensed under the EULA; PRO features require a paid licence. Third-party licenses continue to apply to their respective components.

## Support the project

See [ways to support DeckTech and propose partnerships](SUPPORT_THE_PROJECT.md).
Financial support is optional and separate from technical support.

## Made by Produtora MaxVision

Produtora MaxVision is the studio behind DeckTech, based in São Paulo/Brasil. You can also hire the studio
for separate projects and services; see the [project support guide](SUPPORT_THE_PROJECT.md).
Learn about DeckTech at [decktech.com.br](https://decktech.com.br).

## Support and security

- Reproducible bugs: [open an Issue](https://github.com/produtoramaxvision/DeckTech/issues/new?template=bug_report.yml)
- Ideas: [start a Discussion](https://github.com/produtoramaxvision/DeckTech/discussions/categories/ideas)
- Installation and questions: [SUPPORT.md](SUPPORT.md)
- Direct contact: [contato@decktech.com.br](mailto:contato@decktech.com.br)
- Vulnerabilities: [SECURITY.md](SECURITY.md); do not publish sensitive details in Issues

Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). The repository does not accept source-code pull requests; see [CONTRIBUTING.md](CONTRIBUTING.md).
