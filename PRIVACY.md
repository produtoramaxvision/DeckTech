English | [Português (Brasil)](PRIVACY.pt-BR.md)

# Privacy Notice

Version 1.2. Effective from January 8, 2027, at 00:00 (Brasília time). It replaces version 1.1, of December 30, 2026.

Spanish version: [Español](https://decktech.com.br/privacidad).

**What changed from the notice of September 27, 2026:**

- the notice now covers DeckTech PRO: purchase, licence delivery, activation and licence checks, device places, the Alexa add-on and local integrations;
- new tables show what the free version sends and what PRO sends, with recipient, purpose, retention and legal basis;
- update checks now happen when the app starts with internet, and on Windows the app downloads and installs the update;
- the access records required by the Marco Civil da Internet and the retention periods for the sale and withdrawal records are added;
- the supplier list (Stripe, Resend, Cloudflare, Amazon Web Services), international transfer and your rights without an account are added.

**What changed from version 1.0 to version 1.1:**

- the notice says that the licensing service stores, in UTC, the date and time of issuance of each licence and the date and time of the first activation of a computer with it;
- the requests for the update manifest on GitHub, on Windows and on macOS (in the check for a required minimum version), now appear in the table of what the free version sends;
- on Windows, the update is installed when you quit DeckTech (Quit from the tray menu), no longer when you close the app;
- the minimum-version rule is active from app version 0.1.2;
- the sentence on how long the sale record is kept now says "at least 5 years" and explains what happens after that period: the service erases the e-mail hash (`sub`) of cancelled licences and keeps the rest of the record; the record of a licence that is still active stays while the licence exists, because the licence needs it to keep working and for you to ask for the code again, manage devices or ask for a new code;
- cloud access records for the DeckTech Alexa add-on are kept for 6 months and deleted automatically after 186 days, distinct from the 183 days for access records at decktech.com.br/pro.

**What changed from version 1.1 to version 1.2:**

- the notice describes the phone camera, vMix and Apple Shortcuts;
- the licence check also runs about every 6 hours while DeckTech is open;
- the notice corrects the sentence about the licence code, which is sent at activation;
- the notice says that the Alexa connection is not open to customers yet and what the certification test button sends;
- it now lists the dispute and returned-payment records, the automatic reply of the contact e-mail, Meta in the list of providers, the marketing consent at Google and the donation link;
- the DeckTech window on Windows may show website icons for public shortcuts (Google or GitHub), with the same domain-only rule as the phone deck; shortcuts on your own network stay as a letter.

The party responsible for this notice (the controller, under the LGPD) is Produtora MaxVision, CNPJ 38.386.434/0001-44, Diadema/SP. Supplier address: Rua Orense, 41, Diadema/SP, Brazil. For any privacy matter, including exercising your rights, e-mail [contato@decktech.com.br](mailto:contato@decktech.com.br) and identify the message as a privacy matter. MaxVision is a small processing agent and has not appointed a data protection officer, under Resolution CD/ANPD No. 2/2022. This e-mail address is the communication channel for data subjects.

## In short

DeckTech has no account and no Produtora MaxVision telemetry. The free version works on your local network and only uses the internet for the requests listed below (including the update manifest that DeckTech fetches from GitHub on Windows and macOS). DeckTech PRO adds a purchase, a licence activation, background checks and, if you want it, the Alexa add-on. Each one is described below: what leaves your network, to whom, why and for how long.

## What the free version sends

| When | What DeckTech does | Where to | What goes along |
|---|---|---|---|
| On Windows, when it starts with internet and when the panel asks whether there is a new version (at most once every 10 minutes) | Requests the page of the latest version | GitHub | An ordinary secure connection, with no account, access code, app list or settings. GitHub sees the normal technical connection data, such as the IP address |
| On macOS, when the main window opens and when you ask | Fetches the update manifest, a public file with a digital signature, to see whether there is a new version | GitHub | The program's identification (`DeckTech-update/1`) and the technical connection data |
| On macOS, when DeckTech opens and while it still has to check whether a minimum version is required: about every 60 seconds, including while the mandatory-update screen is open, while the requirement is postponed (for example during a live broadcast, with a phone in use, when you chose to continue today, or when the new version has not reached your computer yet), and when the requirement could not be confirmed, comes from an old check saved without internet, or has gone 30 days without being checked (DeckTech shows a warning). When it opens, the request repeats about every 5 seconds if DeckTech does not yet know whether OBS is streaming or recording during an active update requirement | Fetches the update manifest, a public file with a digital signature, to decide whether a minimum version is required | `raw.githubusercontent.com` (GitHub) | The program's identification (`DeckTech-update/1`), with no account, licence, app list, settings or other personal data. GitHub sees only the secure request (HTTPS) and the normal technical connection data, such as the IP address |
| On Windows, 30 to 90 seconds after DeckTech starts and then about every 6 hours (after a failure, again in 15 minutes, 1 hour and 6 hours) | Fetches the update manifest, a public file with a digital signature, to decide whether to offer an update and whether a minimum version is required | `raw.githubusercontent.com` (GitHub) | The program's identification (`DeckTech-update/1`), with no account, licence, app list, settings or other personal data. GitHub sees only the secure request (HTTPS) and the normal technical connection data, such as the IP address |
| On Android, when you tap update | Downloads the installer of the new version | GitHub | The download request and the technical connection data |
| On macOS, when you choose to install an update | Downloads the file of the new version | GitHub | The download request and the technical connection data |
| On Windows, when there is a new version | Downloads the installer and installs it when you quit DeckTech (Quit from the tray menu) or with the update button | GitHub | The download request and the technical connection data |
| When showing website shortcuts on the phone deck | Fetches the website icon | Google's icon service, or GitHub files for GitHub shortcuts; the site's own icon is a fallback | The site's domain (Google) or the icon address, and the technical connection data |
| On Windows, when showing website shortcuts in the DeckTech window | Fetches the site icon | Google's icon service or GitHub assets for GitHub shortcuts | Only the site's domain (Google) or the icon address; addresses on your own network are not requested |
| On macOS, when showing website shortcuts | Fetches the site's page and icons | The site, the icon addresses it specifies and, for some well-known sites, a fixed icon address | The address requested and the technical connection data |
| When you open websites and links through DeckTech | Opens the site or the link | The site you opened | What the browser and the site normally exchange; each site's policy applies |

On Windows, public website shortcuts in the DeckTech window use the table's icon requests; shortcuts on your own network keep the letter. DeckTech does not send Produtora MaxVision an account, access code, app list, settings or usage data. Update checks are described in the dedicated section below.

## What PRO sends

| Feature | What leaves your network | To whom | When |
|---|---|---|---|
| Purchase | What you type on the payment page (for example e-mail, name, country and payment method details) | Stripe | At purchase |
| Licence delivery | Your e-mail and the licence code, to send the message | Resend, e-mail provider | After payment and when you ask for it again |
| Activation | The licence code, a public key created on your computer for this purpose, the DeckTech version and the system type (Windows or macOS) | MaxVision licensing service, on Cloudflare | Once per computer |
| Checks | A random number that identifies the computer's place, a counter, the DeckTech version, the system type and a signature made on the computer | MaxVision licensing service, on Cloudflare | While DeckTech is open and online: about every 6 hours (after a failure, again in 1, 6 and 24 hours), on start when that interval has already passed or PRO is paused, and when you click "Check now" |
| Releasing or changing places | The random place number and the number of phone places | MaxVision licensing service, on Cloudflare | When you release or change |
| Managing places on the website | The e-mail you type, only to receive a single-use link | MaxVision licensing service, on Cloudflare; e-mail through Resend | When you ask |
| Alexa add-on (only if you turn it on) | The licence code and the proof of the computer's activation (once), the DeckTech version, the name, type and code of each action you allow for Alexa, the on or off state of recording and streaming, and the commands received | MaxVision cloud, on Cloudflare, and an adapter on Amazon Web Services. Amazon handles what you say to Alexa | While the add-on is active |
| Home Assistant, "Show up in Home Assistant", Philips Hue, vMix, Apple Shortcuts and requests from outside | Nothing goes to MaxVision. The data goes to what you configure: your Home Assistant, your message server, your Hue bridge, your vMix. An Apple Shortcut does whatever you set it to do | Those services, at the address you provide, which may be outside your network | When you use it |

The connections in this table only happen when you buy, activate or use PRO. DeckTech PRO has no user account: after the purchase, MaxVision does not ask for a profile or a password for PRO to work. The Alexa add-on only uses the DeckTech cloud if you turn it on.

## Update check

DeckTech checks whether there is a new version when it starts with internet (on Windows, also about every 6 hours while it is open), by contacting GitHub, where releases are published, as described in the first table. On Windows, DeckTech downloads the update from GitHub and installs it when you quit DeckTech (Quit from the tray menu) or with the update button; on macOS and Android, installation still depends on your confirmation. On Windows and macOS, DeckTech also fetches the update manifest from GitHub, as described in the first table. GitHub may log technical connection data, including IP address, date, time and user agent, acting as an independent controller under its [Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Produtora MaxVision does not receive those records individually, and the request carries no account, licence, app list or usage data.

MaxVision may set a minimum DeckTech version for security, correction of a serious defect or compatibility, under the EULA. That rule is active from app version 0.1.2.

## On your computer and your network

DeckTech operates primarily on the local network, with no account and no Produtora MaxVision telemetry. The computer stores the main configuration, the access code, the private key of the security certificate and, if you set one, the OBS WebSocket password (in `.obs-password`, readable only by your user account). The OBS password is never sent back to clients. Clients receive the data the deck needs and retain their session; Android also stores the computer's address and the certificate's security code. The certificate's private key is not sent to clients. That data travels only among devices you connect to your local network.

In DeckTech PRO, the computer also stores the licence code, the proof of activation and, encrypted, the passwords and access codes of the integrations you set up (for example, access to your Home Assistant). The licence code is sent to MaxVision at activation, as the PRO table shows, and, if you turn on the Alexa add-on, when it registers. The access details of the integrations stay on the computer and are not sent to MaxVision.

## Phone camera (PRO)

- **What is captured:** only the video from the phone camera, without audio. The camera opens on the phone when you tap to start.
- **Permissions:** the phone asks your permission to use the camera. Sending only starts after you allow the request on the computer.
- **Where it goes:** from the phone to your Windows computer, over your local network, with no server in between. The computer publishes the picture as an NDI® source. While it lasts, any NDI® program on that network can see the picture.
- **What is kept:** DeckTech does not record the video, and MaxVision does not receive it. The phone keeps your camera choices on the device itself, such as side, quality and lens. NDI® programs from other companies may record what they receive; each one has its own rules.
- **When it stops:** when you end it, or when DeckTech leaves the phone screen: the app turns the camera off and sending ends. To go on, tap to start again.
- **People in the picture:** tell anyone who may be filmed. You are responsible for how the image is used.
- **Where it works:** in the DeckTech app for Android. On iPhone the camera is not available yet.

## DeckTech PRO purchase

- **When you click buy**, you leave the MaxVision site and go to Stripe's payment page, which has its own policy and cookies. MaxVision does not receive card data.
- **Data:** what the payment page asks for (for example e-mail, name, country and payment method details, and the IP address). MaxVision sees the e-mail and the payment status in Stripe's dashboard, and receives payment, returned-payment and dispute notices from Stripe. Stripe keeps the payment data for the period the law requires of it, under the [Stripe policy](https://stripe.com/privacy#security-and-retention).
- **What MaxVision's licensing service stores:** the licence identifier, the Stripe session and payment identifiers, a keyed hash of the e-mail stored as `sub` (a hash made with a secret key, not the e-mail), the licence code issued, the date and time, in UTC, of issuance and of the first activation of a computer with that licence code (a new code issued on request has its own), other dates, the state (active, cancelled or in dispute) and whether the e-mail was sent. The e-mail itself is not stored in that service or written to its logs. That scrambled value is still personal data, because MaxVision can recompute it from the e-mail; we treat it as such.
- **Disputes and returned payments:** the service also stores the record of disputes and fraud warnings received from Stripe, with their identifiers, date, state and whether the reason is fraud, and the record of returned payments, with identifiers, date, amount, currency and state. Fraud warnings are kept for at most 5 years; the other records stay with the sale record.
- **Resend:** receives your e-mail and the licence code to send the message, and may keep delivery records under the [Resend policy](https://resend.com/security/gdpr).
- **Why:** to sell, deliver the licence, send it again when you ask, cancel it when the full payment is returned or a dispute is lost, and support you.
- **Withdrawal through the page:** the e-mail you enter is used to immediately send, through Resend, a receipt and a confirmation link, as Decree 7,962/2013 requires (article 5, paragraph 4). For 30 minutes the service stores the buyer's `sub` (keyed hash of the e-mail) and the link's cryptographic digest; the digest is deleted when the link is used or, if it is not, in the next maintenance run after it expires (the routine runs every 10 minutes). The e-mail and the link itself are not stored. After confirmation, the request is recorded with its date, the purchase and returned-payment identifiers and the processing state, without the e-mail. That record allows returning the payment through Stripe, cancelling the licence and proving that the request was handled, and it is kept for 5 years, like the sale record. Legal basis: compliance with a legal obligation (LGPD, art. 7, II; Brazilian Consumer Protection Code, article 49; Decree 7,962/2013, article 5) and performance of a contract (art. 7, V). If the request is confirmed while a dispute of the payment is open, its record also keeps the `sub` (keyed hash of the e-mail), for the same period.
- **For how long:** the sale record (the licence, the Stripe payment identifiers, the dates and the state) is kept for at least 5 years, counted from the start of the year after the purchase, even if the licence is cancelled (National Tax Code, article 173; Brazilian Consumer Protection Code, article 27; LGPD, art. 16, I). After that period, the record of a licence that is still active stays while the licence exists, because the licence needs it to keep working and for you to ask for the code again, manage devices or ask for a new code. The service erases the `sub` (the keyed hash of the e-mail) of cancelled licences. The daily routine does this and, if there are many, the rest is erased on the following days. The other data of the sale record stays, without the hash of your e-mail. When a code was replaced by a new one, the period counts from the original purchase, and a licence counts as cancelled only if the last one of the sequence is cancelled. The `sub` of an active licence or a licence in dispute is never erased. The other data in this section stays while the licence exists. We erase on a verified request everything the law does not oblige us to keep.
- **Legal basis:** performance of a contract (LGPD, art. 7, V), to sell and deliver the licence; compliance with a legal or regulatory obligation (art. 7, II), to keep the sale record and the tax documents.
- **Request limit:** for licence re-send, device management and withdrawal requests, the service stores, per day, a counter tied to the keyed hash of the e-mail typed, only to limit abuse (legitimate interest, LGPD, art. 7, IX). That counter is deleted after 30 days.

## Activation, checks and places

- **Data sent:** those in the PRO table. The public key is generated by DeckTech on your computer; the private key stays there and never leaves. DeckTech does not send the computer's name, serial number or hardware identifiers. Phones and tablets send nothing to the licensing service: the computer controls their places.
- **What the licensing service stores:** the random place number, the licence identifier, the computer's public key, the number of phone places, a counter, the place state (active, released or cancelled), the system type, the DeckTech version, and the days (without time) of activation, of the last check (at most once a day) and of release. It also keeps a log of place events (type and day) to apply the activation limits. A scrambled value of the single-use link sent by e-mail is kept for 30 minutes.
- **Why:** to count the plan's devices, apply the device limit, know whether the licence was cancelled and prevent the same code from being used by many people.
- **For how long:** while the licence exists; a released place is erased 180 days after release; the place event log is kept for 400 days.
- **IP address:** Cloudflare processes the IP address to deliver the connection. To limit abuse, the licensing service uses the IP address as a request-counting key for a few minutes (about 5) and does not write it to the service's operating logs. The IP address is also kept as an access record, described in the section "Access records".
- **Legal basis:** performance of a contract (LGPD, art. 7, V); prevention of fraud and misuse of the licence, as an informed purpose (art. 6, I) and, for the abuse limits, legitimate interest (art. 7, IX).

## Access records

- **Alexa cloud scope:** the DeckTech cloud also keeps the IP address, UTC date/time and type of service only for the host app and account-linking page (validated computer operations, valid linking forms and successful linking). Calls from Amazon servers or the AWS adapter, including Alexa commands and access exchanges, do not create user access records. Health probes, stateless challenges, unknown pages, wrong methods and refused requests do not create cloud access records. No request body, parameters or access codes are stored in these records. For 6 months. The DeckTech cloud's automatic routine deletes these records after 186 days, including after removing the computer from the service. Restricted access is as described under "Who can see them" below.

- **What is kept (decktech.com.br/pro):** each time the pages and services at decktech.com.br/pro are used (completed purchase, licence recovery, withdrawal, device management, activation without internet, DeckTech's connections to activate, check and release the licence, and Stripe's payment notices), MaxVision's licensing service keeps the IP address, the date and time (in UTC) and the type of page or service used. It does not keep e-mail, request content, licence code or the full address with parameters.
- **Why and legal basis:** compliance with a legal obligation (LGPD, art. 7, II). The Marco Civil da Internet (Law 12,965/2014, article 15) requires an internet application provider organized as a legal entity that carries on the activity in an organized, professional manner and for economic purposes to keep access records, confidentially, in a controlled and secure environment, for 6 months.
- **For how long (decktech.com.br/pro):** 6 months. The licensing service's automatic routine deletes those records older than 183 days.
- **Who can see them:** no page or service of the site shows these records. They are stored in an encrypted database (Cloudflare D1) and only MaxVision, which administers it, has access. MaxVision hands them to third parties only by court order (Law 12,965/2014, articles 10, paragraph 1, and 15, paragraph 3). The police or administrative authority and the Public Prosecutor's Office may request, as a precautionary measure, that they be kept longer (article 15, paragraph 2); delivery still depends on a court order.

## Alexa add-on

- **Availability:** the Alexa connection is not open to customers yet: it is waiting for Amazon's certification, and you cannot connect your Alexa account to DeckTech yet. The Alexa card has, under "Advanced", the button "Turn on for certification test". If you use it, the computer registers with the DeckTech cloud and sends what this section describes, plus the receipt of the latest licence check (and, later, the receipt of each new check), a signature made on the computer and the system's language code (for example, en-US).
- **Only if you turn it on.** The add-on is optional. Free DeckTech, and PRO without the add-on, do not use the DeckTech cloud.
- **Data sent when you turn it on:** the licence code and the proof of the computer's activation (used once at registration; the cloud keeps only scrambled values of the licence identifier and of the place identifier), the DeckTech version, and the name, type and code of each action you allow for Alexa. The name is text you write and may contain personal data.
- **What the cloud stores:** the computer's identifier in the cloud, a scrambled value of its key, the scrambled value of the licence identifier, the state, the creation date and the date of the last connection (written at most once an hour), the DeckTech version, the allowed actions (name and type), the links with Alexa (identifier, creation date and day of last use, and scrambled values of the access codes), the on or off state of recording and streaming, and, for 10 minutes, a record to avoid repeating the same command. We keep no command history.
- **When you ask Alexa for something:** Alexa sends the request to the adapter, which passes it to our cloud as the code of an action, not as the spoken text, and the cloud passes it on to your computer. MaxVision does not receive your Amazon account, e-mail or password.
- **IP address:** Cloudflare processes it to deliver the connection. To limit abuse attempts, the cloud uses a scrambled version of the IP, with a key that changes every day, for up to 24 hours. Separately, access records for the host app and account-linking page only keep the actual IP for 6 months (deleted after 186 days), under Marco Civil da Internet article 15. Amazon-server and AWS-adapter calls are excluded; removing the computer does not delete these legally retained records.
- **Amazon:** Amazon handles what you say to Alexa and the action names, as an independent controller, under [its privacy policy](https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ). The add-on's adapter runs on Amazon Web Services (US East region, N. Virginia), sees the access codes and action codes in transit and keeps no command history.
- **For how long:** while the connection exists. Computer connections unused for 180 days are erased; links with Alexa unused for 365 days too. You can erase everything, except the access records, kept by law for 6 months (Marco Civil da Internet article 15), at any time, in DeckTech, with "Forget this computer".
- **Legal basis:** performance of a contract (LGPD, art. 7, V), because the add-on is part of the licence; legitimate interest (art. 7, IX) for the abuse limits.

## Local integrations

Home Assistant, "Show up in Home Assistant", Philips Hue, vMix, Apple Shortcuts and requests from outside DeckTech do not go through MaxVision. DeckTech connects to the address you provide: your Home Assistant, your message server, your Hue bridge and the computer running vMix. You choose that address, and it may be outside your network; the data then travels there over the internet and follows the rules of whoever receives it. Apple Shortcuts run on your Mac or on the iPhone you tap. DeckTech does not use Philips Hue's internet bridge discovery service: the bridge is found on your local network or at the address you type. The passwords and access codes for those services are stored, encrypted, only on your computer. The addresses and the message server's user name stay in the PRO settings file, also only on your computer, not encrypted. DeckTech uses no password for vMix.

Requests from outside (for example, from an iPhone shortcut or a Home Assistant rule) reach your computer over the local network and only run the actions you allow, with an access code that you create. On connections without encryption, that code can be read by other devices on the same network; use it only on a trusted network and revoke the code if you suspect it was exposed.

## Suppliers and their roles

| Supplier | What for | Role | Policy |
|---|---|---|---|
| Stripe | Payment and returned payment | Independent controller for payment data; MaxVision receives the result | [Stripe policy](https://stripe.com/br/privacy) |
| Resend | Sending the licence e-mail | Processor | [Resend policy](https://resend.com/legal/privacy-policy) |
| Cloudflare | Hosting the site, licensing service, Alexa add-on cloud, receiving the contact e-mail | Processor | [Cloudflare policy](https://www.cloudflare.com/privacypolicy/) |
| Amazon Web Services | The Alexa add-on adapter | Processor | [AWS policy](https://aws.amazon.com/privacy/) |
| Amazon (Alexa) | Voice and action names | Independent controller | [Amazon policy](https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ) |
| GitHub | Releases and updates; public reports | Independent controller | [GitHub statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) |
| Google | Website icons on the phone deck and in the DeckTech window on Windows (the window does not request addresses on your own network) | Independent controller | [Google policy](https://policies.google.com/privacy) |
| Google (Analytics and Tag Manager) | Audience measurement of the site | Processor | [Google policy](https://policies.google.com/privacy) |
| Stape | Hosting of the site's tagging server (server.decktech.com.br) | Processor | [Stape policy](https://stape.io/privacy-policy) |
| Meta | Measurement of the site's campaigns and ads, only with consent | Handles the data under its own policy | [Meta policy](https://www.facebook.com/privacy/policy/) |

Messages sent to contato@decktech.com.br reach MaxVision's mailbox through Cloudflare's e-mail forwarding service. Anyone who writes to that address may receive an automatic confirmation, sent through Cloudflare. So that it is not repeated on the same day, the service keeps a cryptographic digest of the sender's address for 24 hours; an hourly routine deletes the expired ones (legitimate interest, LGPD, art. 7, IX).

## International transfer

These suppliers may process data outside Brazil, especially in the United States: Cloudflare's network is global, and the Alexa add-on adapter runs in the US East region of Amazon Web Services. Basis: transfer necessary to perform the contract (LGPD, art. 33, IX, combined with art. 7, V), or contractual safeguards (art. 33, II), depending on the supplier. Measurement data sent to Google Analytics may also be processed by Google and Stape outside Brazil.

## Your rights, without an account

The LGPD (Law 13,709/2018, art. 18) gives you, at any time and on request: confirmation that we process your data; access to the data; correction of incomplete, inaccurate or outdated data; anonymization, blocking or erasure of unnecessary or excessive data or data processed in breach of the law; portability to another provider; erasure of data processed with your consent; information about the entities we share data with; information that you may refuse consent and about the consequences; and withdrawal of consent.

Data that the law obliges MaxVision to keep (the sale record and the access records) cannot be erased before the legal period ends (LGPD, art. 16, I).

Since DeckTech has no account, MaxVision has no profile of you. To exercise your rights:

- e-mail [contato@decktech.com.br](mailto:contato@decktech.com.br) with the subject "Privacidade", from the e-mail used at purchase; we compute the scrambled value of that e-mail and look for the purchase and the computers tied to the licence; you do not need to send documents;
- if you turned on the Alexa add-on, you can erase everything, except the access records, kept by law for 6 months (Marco Civil da Internet article 15), in DeckTech itself, with "Forget this computer", or ask by e-mail giving the computer code that DeckTech shows;
- confirmation that we process your data, or access to it, is given in a simplified form, immediately, or by a complete statement within 15 days of the request (LGPD, art. 19);
- requests about data held by Stripe, Resend, Amazon, GitHub or Google can also be made to them;
- data subjects may also petition against the controller before the National Data Protection Authority (LGPD, art. 18, paragraph 1).

## Children

DeckTech is not directed to children.

## This website

The decktech.com.br website is hosted on Cloudflare, which processes technical request data such as IP address to deliver and protect it, under the [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/). Google Tag Manager and Google Analytics load on every visit, as described in "Audience measurement" below. Without marketing consent, the pages load no third-party marketing tracking resources; Cloudflare may set its own technical security cookies under its policy. Cloudflare Web Analytics measures visits to the site without cookies and without identifying the visitor. Theme and language preferences are stored only in your browser. The purchase links lead to Stripe's payment page, and links to GitHub (Issues, Discussions and releases) lead to GitHub; public submissions there follow its own terms and privacy policy. The support page has a voluntary donation link that leads to a Stripe payment page.

## Audience measurement

The site uses Google Analytics 4, loaded through Google Tag Manager, to understand how it is used: pages viewed, views of the pricing section and clicks on downloading, on buying DeckTech PRO and on links to other sites. The measurements go through DeckTech's own tagging server, at server.decktech.com.br (hosted by Stape behind Cloudflare), before they reach Google. The server receives the visitor's IP address and forwards it to Google Analytics truncated (the last number is set to zero), only so that country and region can be told; the full address is not forwarded.

Until you choose, and if you reject site measurement, Google Analytics receives only cookieless measurements, which do not identify you or link your visits together. If you accept site measurement, Google Analytics sets its own cookies (`_ga` and `_ga_*`, set in your browser by the Google tag) to recognize the same browser across visits. The legal basis for these cookies is your consent (LGPD art. 7, I). Event data stays in the Google Analytics property for 14 months.

You can reject as easily as accept, and change or withdraw the choice through "Cookie preferences" in the footer or from [the home page](https://decktech.com.br/?cookies=1). The choice is stored only in your browser for 12 months. Withdrawal stops later measurement with cookies and removes the cookies the site can read; it does not erase measurements already sent.

If you accept site measurement and buy DeckTech PRO, the Stripe payment link carries a code made of the Google Analytics identifiers of your browser and of your visit (client and session), so that the confirmed purchase can be tied to the visit. MaxVision's licensing service reports the confirmed purchase to Google Analytics through the tagging server only in that case; without that consent the purchase is not measured. Google processes these measurements under the [Google Privacy Policy](https://policies.google.com/privacy).

## Optional marketing cookies

The site uses the Meta Pixel, only with your consent (LGPD art. 7, I), to measure visits and download clicks, measure advertising campaigns and personalize ads. When you accept marketing cookies, the site also tells Google that advertising storage, sending user data for advertising and ad personalization are allowed. When you refuse, those three permissions stay denied. Nothing from Meta loads before you accept marketing cookies. After acceptance, the Pixel uses the first-party cookie `_fbp`, with a lifetime of 90 days, as described in [Meta's Cookie Policy](https://www.facebook.com/privacy/policies/cookies/). Meta Platforms receives the visit and download events and related browser information under [Meta's Privacy Policy](https://www.facebook.com/privacy/policy/); this may involve international transfers and processing outside Brazil. You can reject as easily as accept and withdraw consent through "Cookie preferences" in the footer. Your choice is stored only in your browser for 12 months, separately from the cookie's lifetime. Withdrawal stops subsequent tracking and removes the Pixel's first-party cookies; it does not undo information already sent to Meta after acceptance or remove cookies on Meta's domains.

## Issues and reports on GitHub

When you open Issues, Discussions, or private vulnerability reports, you provide GitHub and the maintainers with the content and profile data you choose to publish. Do not include private certificates, access codes, passwords, licence codes, personal addresses, or unreviewed logs.

## Changes to this notice

Produtora MaxVision may change this notice. The new version will be published on the official channels with its effective date.

## Contact

For privacy questions, e-mail [contato@decktech.com.br](mailto:contato@decktech.com.br) and identify the message as a privacy matter. Use of DeckTech PRO is governed by the [DeckTech PRO Terms](https://decktech.com.br/termos-pro) and use of DeckTech by the End User License Agreement (EULA).
