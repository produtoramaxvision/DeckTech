<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/decktech-logo-dark.webp 1x, assets/decktech-logo-dark@2x.webp 2x">
    <source media="(prefers-color-scheme: light)" srcset="assets/decktech-logo-light.webp 1x, assets/decktech-logo-light@2x.webp 2x">
    <img src="assets/decktech-logo-light.webp" width="180" alt="DeckTech">
  </picture>
</p>

<h1 align="center">DeckTech</h1>

<p align="center"><a href="README.md">English</a> | <a href="README.pt-BR.md">Português (Brasil)</a> | <a href="README.es.md">Español</a> | <strong>Русский</strong> | <a href="README.zh-CN.md">简体中文</a></p>

DeckTech превращает Mac или компьютер с Windows в хост удалённой док-панели приложений. Приложение запускает локальный сервер Node.js и предоставляет свой интерфейс устройствам в той же сети через Android-приложение (APK), PWA на iPhone или браузер.
С DeckTech PRO телефон также управляет домом через Home Assistant и Philips Hue, отправляет камеру телефона как видеоисточник NDI® в OBS и другие программы в локальной сети с компьютера Windows с установленным бесплатным NDI® Runtime (только видео, без звука; нужно приложение Android; недоступно на Mac и iPhone) и переключает входы vMix в предпросмотр с клавиш панели после подключения vMix на странице PRO. NDI® is a registered trademark of Vizrt NDI AB. [ndi.video](https://ndi.video/)

Это руководство относится к DeckTech v0.1.4.

В этом публичном репозитории размещены только документация, поддержка сообщества и официальные релизы. DeckTech — проприетарное программное обеспечение, его исходный код не публикуется.

Ответственная сторона и лицензиар: Produtora MaxVision, São Paulo/Brasil.

> **Языки интерфейса.** Это русский перевод англоязычной документации. Интерфейс DeckTech существует на португальском (Бразилия), английском и испанском языках, русского интерфейса нет. Панель на телефоне (PWA в браузере и WebView приложения Android) использует португальский, если язык устройства начинается с `pt`, испанский, если с `es`, и английский во всех остальных случаях. В нативных сообщениях APK Android (обновление, сопряжение, офлайн, экран принятия EULA) побеждает первый поддерживаемый язык в упорядоченном системном списке: например, en-US перед es даёт английский, а pt-BR перед es — португальский (Бразилия), по тому же правилу, что и публичная landing. Юридический текст EULA остаётся на португальском и английском. В Windows окно хоста следует языку отображения системы (португальский, английский или испанский) и не имеет переключателя в приложении; в macOS у хоста есть переключатель языка (Português/English/Español). Поэтому на устройстве с русским языком вы увидите английский интерфейс. Названия кнопок, вкладок и меню приложения указаны здесь так, как их показывает само приложение.

## Загрузка

| Платформа | Прямая ссылка |
|---|---|
| Windows 10 или 11 (64 бита, x64, сборка 10240 или новее) | [`DeckTech-Setup.exe`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/DeckTech-Setup.exe) |
| Android 5.0+ | [`decktech.apk`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/decktech.apk) |
| macOS 14+ | [`DeckTech-macOS.dmg`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/DeckTech-macOS.dmg) |

Также можно открыть [последний релиз](https://github.com/produtoramaxvision/DeckTech/releases/latest) и файл [`SHA256SUMS.txt`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/SHA256SUMS.txt). Никогда не устанавливайте отладочный APK (Debug) и файлы, полученные неофициальными способами.

## Установка с помощью ИИ-агента

Вставьте следующий запрос в своего агента для программирования или работы с компьютером, чтобы установить DeckTech и научиться им пользоваться.
Агент должен спрашивать разрешение перед изменениями, а ввод паролей и подтверждения безопасности оставлять вам.

```text
Help me install and set up DeckTech. Respond in my language and ask before each step that changes my system. Detect my OS: Windows 10/11, 64-bit x64, build 10240 or later, or macOS 14 or later; stop if unsupported. Read the README and manual from the official produtoramaxvision/DeckTech GitHub repository, and follow their documented installation steps without inventing command flags. Download release files ONLY from https://github.com/produtoramaxvision/DeckTech/releases/latest: DeckTech-Setup.exe for Windows, DeckTech-macOS.dmg for macOS, decktech.apk only if I want Android, SHA256SUMS.txt, and optionally DeckTech-macOS.dmg.sha256. Verify each artifact's SHA-256 against SHA256SUMS.txt BEFORE running or opening it; stop if a checksum is missing or differs. On Windows, run the installer; if SmartScreen appears, let me confirm the official source and matching hash and select More info / Run anyway only if I accept the risk. On macOS, open the DMG and drag DeckTech to Applications; let me Control-click DeckTech, choose Open and confirm; if Gatekeeper blocks it, try once and use System Settings > Privacy & Security > Security > Open Anyway. Never ask for, receive or type passwords; never disable security software or run as administrator beyond what the installer itself asks. Leave password entry and security confirmations to me. Guide first use in order: open DeckTech, let me read and accept the licence, pair my phone using the QR code / six-digit access code on the same Wi-Fi, pin my first apps, optionally connect OBS with me entering its password privately, optionally activate PRO with me entering my licence privately, and show me the manual in the same repository. Explain each step and stop for my approval before changes.
```

## Установка и первый запуск

### Windows

1. Скачайте и запустите `DeckTech-Setup.exe`.
2. Текущий установщик не подписан. Если появится Microsoft Defender SmartScreen, убедитесь, что файл получен из этого репозитория и его SHA-256 совпадает; выбирайте **More info** и **Run anyway** только если принимаете риск. Если в Windows выбран другой язык, SmartScreen покажет эти названия в переводе.
3. При первом запуске DeckTech показывает лицензионное соглашение (EULA): установите флажок согласия, чтобы активировать **Accept and start**, или выберите **Decline and quit**, чтобы закрыть приложение. Отказ не запоминается: соглашение будет показано снова при следующем запуске, а приложение останется установленным, пока вы не удалите его в **Settings > Apps**.
4. Для DeckTech нужна Windows 10 или 11 (64 бита, x64, сборка 10240 или новее); установщик отказывается работать на более ранних версиях и в 32-битной Windows. Интерфейс хоста в Windows следует языку отображения системы (португальский, английский или испанский): на вкладке **Connect** показаны локальный адрес и шестизначный код доступа — адрес появляется здесь, только если компьютер подключён к локальной сети (Wi-Fi или Ethernet), а не только к VPN.

### macOS

1. Скачайте `DeckTech-macOS.dmg`, откройте образ и перетащите DeckTech в **Applications**.
2. Приложение подписано по схеме ad hoc и не нотаризовано. Щёлкните **DeckTech** с зажатой клавишей Control, выберите **Open** и подтвердите. Если Gatekeeper блокирует запуск, попробуйте один раз и используйте **System Settings > Privacy & Security > Security > Open Anyway**. Эти названия macOS отображаются на языке вашей системы.
3. При первом запуске примите лицензионное соглашение (EULA), которое показывается перед главным окном.
4. Откройте вкладку **Connect**, чтобы увидеть локальный адрес и код доступа. В отличие от Windows, в приложении для macOS на этой же вкладке есть переключатель языка (Português/English/Español), и подписи следуют выбранному там языку.

### Android

1. Скачайте `decktech.apk` из этого репозитория и разрешите установку из браузера, когда Android об этом спросит.
2. При первом запуске примите лицензионное соглашение (EULA), которое показывается в приложении.
3. На хосте с Windows или macOS откройте **Connect > Android app** и отсканируйте QR-код камерой телефона. После этого APK доверяет только HTTPS-сертификату этого компьютера. Компьютер и телефон должны находиться в одной локальной сети (LAN) или в одной сети Tailscale; ссылка для сопряжения, указывающая куда-либо ещё, отклоняется из соображений безопасности (см. [Устранение неполадок в SUPPORT.ru.md](SUPPORT.ru.md#устранение-неполадок)).
4. Когда приложение находит компьютер автоматически, оно показывает 16-символьный код безопасности (`XXXX-XXXX-XXXX-XXXX`). Подтверждайте, только если он совпадает символ в символ с **Security code** на вкладке **Connect** хоста.
5. Введите шестизначный код доступа. Если сертификат компьютера изменится, приложение попросит подтвердить снова. Если вы открываете ссылку для сопряжения вне приложения (через камеру, браузер или другое приложение), DeckTech запросит дополнительное подтверждение перед подключением (единственное исключение — ссылка, идентичная уже сохранённому в приложении подключению); подтверждайте, только если ссылку только что открыли или отсканировали именно вы.

### iPhone, iPad и браузеры

1. На хосте откройте **Connect > Browser**.
2. Отсканируйте локальный HTTP-адрес или введите его в Safari либо другом браузере.
3. Введите шестизначный код доступа. В Safari используйте **Share > Add to Home Screen**, чтобы установить PWA.

Подключение через браузер использует HTTP в локальной сети. Используйте PWA только в доверенной локальной сети: код доступа управляет доступом, но HTTP не может помешать другому участнику сети наблюдать за трафиком или изменять его. На Android всегда отдавайте предпочтение закреплённому HTTPS-сценарию через QR-код **Android app**.

## OBS Studio

Панель **OBS Commander** умеет переключать сцены, запускать и останавливать запись и трансляцию, а также закреплять сцены в док-панели с помощью звёздочки рядом с каждой сценой. Запускайте OBS на том же компьютере, где работает DeckTech.

1. В OBS откройте **Tools › WebSocket Server Settings** (OBS показывает эти названия на своём языке).
2. Установите флажок **Enable WebSocket server** и укажите **Server Port: 4455**.
3. Оставьте включённым **Enable Authentication** и нажмите **Apply**. OBS сохраняет настройку только после применения.
4. Нажмите **Show Connect Info** и скопируйте пароль.
5. На телефоне вставьте его в панель OBS в DeckTech и нажмите **Save and connect**.

DeckTech подключается и при отключённой аутентификации OBS, но мы рекомендуем оставить её включённой. Сохранённый пароль хранится только на компьютере-хосте, в файле `.obs-password`; он никогда не возвращается на телефон в ответах API и в потоке WebSocket. Если вы вводите его на телефоне, при сохранении он отправляется на хост; для такой настройки лучше использовать Android с HTTPS. Файл защищён ACL только для владельца в Windows и правами `0600` в macOS; DeckTech заново применяет эту защиту при запуске. Ошибки ACL записываются в журнал, а администратор может вернуть себе доступ к файлу.

Если подключиться не удаётся, проверьте, что OBS запущен и его сервер WebSocket включён. При **неверном пароле** снова скопируйте текущий пароль из OBS и сохраните его. Если порт отличается от **4455**, измените его в настройках OBS. Правило брандмауэра для связи DeckTech с OBS не требуется: она остаётся локальной, по адресу `127.0.0.1` на том же компьютере (это не меняет сетевые требования между телефоном и DeckTech).

## Проверка контрольных сумм

Скачайте файл и `SHA256SUMS.txt` в одну папку, затем сравните хеш файла с соответствующей строкой:

```powershell
certutil -hashfile DeckTech-Setup.exe SHA256
```

```sh
shasum -a 256 DeckTech-macOS.dmg
sha256sum decktech.apk
```

[`DeckTech-macOS.dmg.sha256`](https://github.com/produtoramaxvision/DeckTech/releases/latest/download/DeckTech-macOS.dmg.sha256) также позволяет проверить именно DMG.

## Условия, конфиденциальность и компоненты третьих сторон

- [Лицензионное соглашение с конечным пользователем (EULA), на португальском](EULA.md): юридически обязывающая версия; текст на английском — [EULA.en.md](EULA.en.md), вспомогательный перевод. Экран первого запуска в Windows показывает оба текста (сначала английский, если язык вашей системы не португальский); при расхождении между ними преобладает текст на португальском.
- [Уведомление о конфиденциальности](PRIVACY.md)
- [Уведомления о компонентах третьих сторон](THIRD_PARTY_NOTICES.md)
- [Лицензия на эту документацию](LICENSE)

Бинарные файлы скачиваются бесплатно, являются проприетарными и лицензируются по EULA; для функций PRO нужна платная лицензия. Лицензии третьих сторон продолжают действовать для соответствующих компонентов.

EULA и уведомление о конфиденциальности не переводятся: аутентичными считаются тексты на португальском и английском языках ([EULA.md](EULA.md), [EULA.en.md](EULA.en.md), [PRIVACY.md](PRIVACY.md), [PRIVACY.pt-BR.md](PRIVACY.pt-BR.md)); в EULA преобладает текст на португальском. Политика безопасности переведена только на испанский язык ([SECURITY.es.md](SECURITY.es.md)); аутентичными считаются тексты [SECURITY.md](SECURITY.md) и [SECURITY.pt-BR.md](SECURITY.pt-BR.md).

## Поддержите проект

См. [способы поддержки DeckTech и предложения сотрудничества](SUPPORT_THE_PROJECT.ru.md).
Финансовая поддержка добровольна и отделена от технической помощи.

## Создано Produtora MaxVision

Produtora MaxVision — студия, которая стоит за DeckTech, в São Paulo/Brasil. Вы также можете
заказать у студии отдельные проекты и услуги; см.
[руководство по поддержке проекта](SUPPORT_THE_PROJECT.ru.md).
Познакомьтесь с DeckTech на [decktech.com.br](https://decktech.com.br).

## Поддержка и безопасность

- Воспроизводимые ошибки: [создайте Issue](https://github.com/produtoramaxvision/DeckTech/issues/new?template=bug_report.yml)
- Идеи: [начните Discussion](https://github.com/produtoramaxvision/DeckTech/discussions/categories/ideas)
- Установка и вопросы: [SUPPORT.ru.md](SUPPORT.ru.md)
- Прямой контакт: [contato@decktech.com.br](mailto:contato@decktech.com.br)
- Уязвимости: [SECURITY.md](SECURITY.md); не публикуйте конфиденциальные подробности в Issues

Участие регулируется [Кодексом поведения](CODE_OF_CONDUCT.ru.md). Репозиторий не принимает pull request'ы с исходным кодом; см. [CONTRIBUTING.ru.md](CONTRIBUTING.ru.md).
