---
title: Nosmos Privacy Policy
permalink: /privacy/
---
# Nosmos Privacy Policy

**Last updated:** December 2, 2026

Nosmos ("the App") is developed and published by Ryuichi Sumida, an individual developer based in Kyoto, Japan ("we", "us"). This policy explains what information the App handles, what stays on your iPhone, what leaves it and why, and the choices you have. It applies to Nosmos on the App Store worldwide. Region-specific information for the United States and Japan is at the end.

## Summary

- Nosmos keeps your photo analysis, people, imported chats, memories, and conversations on your iPhone. We have no account system, show no ads, and do not track you.
- Two features use AI models that run on servers: making memories with one person (a "run"), and Talk. For these, Nosmos sends the text and the pictures a step needs through our server to AI model providers and gets the result back. Our server keeps neither the request nor the answer.
- Beyond that, only this leaves your iPhone: coordinates from photos sent to Apple for place names; purchases handled by Apple; numbers and fixed codes about each run and each answer in Talk that contain no content; words you choose to send us under “What was missing?”; and copies you choose to make or allow (sharing what Nosmos read and wrote, Agent Access, Export, Back Up, and iOS device backups you have turned on).
- Anonymous usage statistics are sent unless you turn them off (on by default) and never include your content.
- You can delete everything in the App with Settings → Privacy & Data → Clear All Data, or by uninstalling the App. What you chose to share is deleted from our server in the same Settings section.

## Information Stored on Your Device

Nosmos stores the following on your iPhone: the name and details you enter in About You; the results of analyzing your photo library (dates, places, and which photos show the same person); face feature data; the people you name; the chats you import and what Nosmos found in them; the memories Nosmos writes; your conversations in Talk; and app settings.

This data lives inside the iOS app sandbox, encrypted by iOS with your device passcode. You can additionally require Face ID to open the App (Settings → App Lock). We have no technical ability to read, copy, or restore it.

## Photos

With your permission, Nosmos reads your photo library on your iPhone to find dates, places, and people, using Apple's Vision framework and a face model that ships inside the App. This analysis stays on your iPhone.

Pictures leave your iPhone in two cases only: when you make memories with one person (see Making Memories with One Person), and as small thumbnails through Agent Access if you turn it on. Nosmos adds a picture to your photo library only when you save one from the App.

## Faces

To group photos of the same person, Nosmos computes face feature data on your iPhone.

- **Where it is stored:** in Nosmos's database on your iPhone.
- **Where it goes:** it is not sent to us or to anyone else, it is not part of a run, and it is not matched against any external database. It is not included in Export. It is included in Back Up files you create and in iOS device backups you have enabled.
- **Naming:** face groups stay unnamed until you choose to name them.
- **Deleting:** Clear All Data deletes all face feature data. Deleting a person removes their name and hides their group, but the face feature data for those photos stays on your iPhone until you use Clear All Data or uninstall the App; otherwise the same faces would simply be regrouped from your photo library.
- **Other people:** the people in your photos have not agreed to anything through you. You are responsible for using these features lawfully where you live, and some places regulate face recognition of other people even when it happens on a personal device.

## Places

Nosmos does not track your location and never asks for location access. Places come from the location saved inside your photos. To show place names, Nosmos sends coordinates from your photos to Apple's geocoding service: about one lookup for each square kilometer where you took photos, plus the photo you are looking at and the events of a run. These requests go from your iPhone to Apple, are governed by Apple's privacy policy, and carry no Nosmos identity.

## Imported Chats

You can import a chat export from LINE or WhatsApp. Nosmos reads the file on your iPhone. While importing, Nosmos blanks messages that look like passwords, verification codes, bank or card numbers, and ID or passport numbers, and up to two messages that follow them, so that they are neither stored nor sent. This filter can miss some.

A chat contains the other person's messages. They have not agreed to anything through you. Import only chats you took part in, and use this feature lawfully where you live.

## Making Memories with One Person

When you start a run for one person, Nosmos goes through your chat with them and the photos that show them. The steps run on your iPhone, but the reading and writing is done by AI models on servers. Before you start, the App shows what the run will read and its price.

| What a run sends | Details |
| --- | --- |
| The chat with that person | Each message's text, date, time, and sender. |
| Names | The name you gave the person, what they are to you, and both your names as the chat writes them. |
| Pictures | For each event in your photos, a few pictures, reduced in size, including frames taken from videos. |
| What goes with the pictures | The date, the place name, the city you lived in at the time, the camera model, labels of sounds in videos, and up to three pieces of text read from screenshots. |
| What earlier steps found | Facts, places, and dates, so that later steps can check and write. |
| Video clips | Only if you switch on Include videos: short clips with their sound. |

Exact photo coordinates and face feature data are not sent. Your home area is sent as a city with coordinates rounded to about one kilometer.

## Talk

When you ask something in Talk, Nosmos sends through our server to an AI model: your message and the recent messages of that conversation; your name and what you wrote in About You; the names and notes of people you registered; a short summary of your last few days of photos; things you told Nosmos before; your custom instructions; and the results of the searches the model asks for. The searches run on your iPhone, and only their results are sent: text, and, when a result shows photos, up to four of them as small pictures, so that Nosmos can tell you what a photo shows. These are only photos from the memories you made with a person, never another photo of your library. The photos Nosmos showed with its last answer are sent again with your next message, so that you can ask about them.

With each request Nosmos also sends numbers about the answer: which searches ran and how often, how many found nothing, and how many photos were shown. Our server then asks an AI model to pick, from fixed lists, what the question was about (for example a specific memory, the person, numbers, photos, something said in the chat, or advice) and whether it was answered, and keeps only those codes with the numbers, tied to the identifier described under Purchases. It never keeps the question or the answer, unless you switched sharing on (see Sharing). If you tap the thumbs up or down under an answer, that choice is kept with them.

## Our Server and AI Model Providers

Requests for a run and for Talk go to our server. It checks that the request comes from a genuine copy of Nosmos and belongs to a run you bought or to your free run, adds the instructions for the AI model, and passes the request on to the company that runs the model. It returns the answer to your iPhone and keeps neither the request nor the answer. Its log holds only the kind of task, the time, the size of the request and the answer, and the cost.

| Who | Role | What they receive |
| --- | --- | --- |
| Cloudflare, Inc. (United States; servers worldwide) | Runs our server | Every request passes through it and is not stored. |
| OpenRouter, Inc. (United States) | Passes each request to the company that runs the model | The request and the answer. |
| The companies that run DeepSeek V4.1 Flash; our server lets OpenRouter choose only among companies based in the United States (listed below) | Reads the chat, describes pictures, checks facts, writes memories, answers in Talk | Chat text, pictures, and Talk content as listed above. |
| TypeSafe AI, Inc. (United States) | Takes a first look at each picture | One picture and its date. |
| OpenAI's model, run by OpenAI, Google, or Microsoft (United States) | Names the place of a picture, only when the models above cannot | Pictures of one event and what goes with them. |
| Anthropic's model, run by Anthropic, Google, or Microsoft (United States) | Chooses which chat memories to keep, and writes the life events, only if you switch them on | Text from the chat and what earlier steps found. |
| Google (United States) | Watches video clips, only if you switch on Include videos | Short video clips with their sound. |

The companies our server allows for DeepSeek V4.1 Flash, all based in the United States as OpenRouter listed them on November 30, 2026: Cloudflare, Cohere, CoreWeave, Crusoe, DeepInfra, DigitalOcean, Fireworks, Google, InferenceNet, Ionstream, Krea, Modal, ModelRun, Morph, OpenInference, Parasail, Pareto Inference, Particle AI, PrimaLabs, Sail Research, Together, Venice, Wafer. OpenRouter chooses one of them for each request. The same model is also run by companies in other countries; our server does not let a request go to them.

These companies process your content to produce the answer, under their own terms, which can include keeping it, for example to detect abuse, and with some companies using it to improve their models. Their servers may be outside your country.

## Purchases

Runs are sold one at a time through Apple's In-App Purchase, and one run is free. Apple processes the payment. We never see your payment details or Apple ID.

To check a purchase and to give the free run only once, our server receives Apple's signed record of the transaction and an identifier that Apple provides for your copy of the App (the app transaction identifier). For each run we keep that identifier in a form that cannot be turned back into the original, the purchase, and the run numbers described next. If Apple tells us about a refund, we record it.

## Run Numbers

For every run, including the free one, Nosmos sends our server numbers about how the run went: how many messages, photos, and video clips it read; how many events and memories it made; how long each step took; how many AI model calls it made and what they cost; failures by kind; and whether it finished.

As fixed codes and counts it also sends: the category you gave the person (such as partner, family, or friend); which chat app the chat came from; the language of the run; how many calendar years the chat and the photos cover; what you did with the memories, by kind of memory (how many you opened and for how long, kept, shared, wrote a note on, or hid, and the reason you picked for hiding one); and your answer to the question under the timeline ("Did Nosmos find something you'd forgotten?").

These numbers contain no text, names, pictures, places, or dates of events, and never the words of your notes. They are tied to the purchase, cannot be switched off, and are used to set prices, to fix failures, and to learn which memories are worth making.

## Sharing a Run (Optional)

Sharing is off by default. If you switch it on before you start a run, Nosmos also sends us the text of that run: the chat, including the other person's messages; what each step sent to the AI models and what came back; the memories; your edits; the notes you write on memories; and which memories you hid and why. While the switch is on, our server also keeps the text of what you ask in Talk: your message, the searches and their results, and Nosmos's answer. No pictures or videos are shared.

Only the developer reads what you shared, to find out what went wrong and to test improvements, which can mean sending it through the AI model providers again. It is deleted after 90 days, and you can delete it at any time in Settings → Privacy & Data. We never sell it and never train a model on it ourselves.

Separately, if you write under "What was missing?" at the end of a timeline and press Send, those words are sent to the developer whether or not sharing is on. They are kept for 90 days and deleted by the same button.

## Network Connections

Your iPhone connects to the following services, and only for the purposes listed. Nosmos downloads no AI models and contacts no other service.

| Purpose | Who receives the request | What they receive |
| --- | --- | --- |
| Runs, Talk, run numbers, and shared runs | Our server on Cloudflare, which passes run and Talk content to OpenRouter and the AI model providers | As described above. |
| Place names | Apple | Coordinates from your photos. |
| Purchases, and confirming that the App is genuine | Apple | Handled by Apple under its own terms. |
| Agent Access (off by default) | A tool on your own computer | See below. |
| Daily anonymous usage summary (on by default; not sent if you turn off Share Anonymous Usage Data) | TelemetryDeck GmbH (telemetrydeck.com), Germany | Feature use, action counts, technical failure codes, average response times, device model, iOS and App version, language, and a random one-time identifier. No content. Like any internet request it carries your IP address; TelemetryDeck states that it does not store IP addresses. |

## Agent Access

Agent Access is off by default. If you turn it on, Nosmos listens on your local network while the App is open, and any tool that has the address and your access token (for example Claude Code on your Mac) can search your memories and receive matching text and photo thumbnails. That information leaves your iPhone and goes to the connected tool. Depending on the tool and how you configured it, the tool may send what it retrieved to a cloud AI provider or store it. Those copies are controlled by that tool and provider, not by Nosmos, and turning Agent Access off does not delete information a tool already retrieved.

Agents can read but never change your data. Nosmos does not publish the address to the internet; your network's configuration determines who can reach devices on it. Turning Agent Access off stops the listener immediately, you can regenerate the token at any time, and Clear All Data deletes it.

## Backups and Export

- **Back Up (manual):** creates a single file containing Nosmos's database (including face feature data) and your settings. Nosmos does not encrypt this file; you choose where to keep it (for example the Files app or your own iCloud Drive), and from then on it is outside the App. Treat it as sensitive, since Restore rebuilds Nosmos from it.
- **Export Data:** writes your days, your people, and, if you choose, chat statistics and Talk conversations as Markdown files, for your own use. Face feature data is never exported.
- **iOS and iCloud device backups:** if you have iCloud Backup or computer backups turned on, iOS includes Nosmos's data in those backups, encrypted and handled by Apple under Apple's terms.
- **Deleting in Nosmos does not delete copies you have already made** with Back Up, Export, Agent Access, or device backups, and it never touches your Photos library.

## Anonymous Usage Statistics (Optional)

The App contains no advertising SDKs, sets no cookies, and does not track you across apps or websites. We do not sell or share personal information and we do not engage in targeted advertising.

Sharing usage statistics is **on by default**. Unless you turn off Share Anonymous Usage Data (Settings → Privacy & Data), the App sends one anonymous summary per day to TelemetryDeck GmbH, a privacy-focused analytics provider in Germany. The summary contains: which features you used; how long each area of the App was open; how far the photo analysis has progressed; counts of actions such as messages sent, imports, backups, runs started, memories opened, kept, or hidden, searches Talk made, and thumbs given; the first time you reach each step from installing the App to a first timeline, and how many hours that took; how many days ago (in ranges) your first run finished; technical failure codes (for example a paused photo analysis); average response times; whether Photos and Notifications access is granted; the approximate size of your photo library (in ranges); how many weeks since you installed the App; and device details: model, iOS version, App version, language, region, time zone, screen size, and display and accessibility settings. Each summary carries a random identifier generated for that summary alone, so summaries cannot be linked to you, your device, or to each other. Summaries never include photos, messages, prompts, answers, names, places, or any other content. Nothing is counted for this summary while the setting is off. Turning it off stops counting immediately and discards the unsent day. We use these statistics only to understand which features are used and what fails. Because this data cannot identify you, Do Not Track and Global Privacy Control signals do not change it.

Apple may share crash reports with us if you chose to share analytics with app developers in iOS Settings; that sharing is controlled by Apple.

Notifications are generated on your device. Nosmos does not send notifications from a server.

## Retention and Deletion

- **On your iPhone:** your data stays for as long as you keep it. You can delete individual items, or everything at once with Settings → Privacy & Data → Clear All Data. Uninstalling the App deletes all Nosmos data on that device. See Faces for what deleting a person does.
- **Content sent for a run or for Talk:** not kept by our server unless you switched sharing on. The AI model providers handle it under their own terms.
- **What you shared:** a shared run is kept for 90 days from the day the run was opened, a shared answer in Talk for 90 days from the answer, then deleted automatically. You can delete them sooner in Settings → Privacy & Data. Uninstalling the App does not delete them, so delete them in Settings first, or email us.
- **Words sent under "What was missing?":** kept for 90 days from the day we received them, and deleted by the same button.
- **Run numbers and the codes about Talk's answers:** contain no content and are deleted 2 years after the run was opened or the answer was given, together with our server's log lines of that time.
- **Purchase records:** a purchase or the free run is deleted 7 years after the run was opened, and the identifier from Apple once no run of yours is left. Until then the free run is not given a second time.

## Security

Data on your iPhone is protected by the iOS sandbox and device encryption, and optionally by App Lock. Everything sent to our server travels over HTTPS. Our server keeps no copy of the content of a run or of Talk. A shared run and the run numbers are stored in our Cloudflare account, which only the developer can access; there is no public address and no way to read a shared run through the App. Protect your device passcode, your Agent Access token, and any backup files you create.

## Support Correspondence

If you contact us, we receive what you send: your email address, your name if you include it, your message, and any screenshots or files you attach. We use it only to answer you and to investigate the problem you report. Email to our support address is forwarded by Cloudflare to Google's Gmail service, where we receive and store it; the servers of both may be located outside your country. We keep support threads until the issue is resolved and delete them within one year after that. Please do not send memories or other people's information unless it is needed to solve your problem. In-app deletion does not delete email you have sent us; ask us and we will delete it.

## Children

Nosmos is not directed to children under 13, and we do not knowingly collect personal information from children under 13. If you believe a child has sent us personal information, contact us and we will delete it.

## Your Rights and Choices

You control the data on your iPhone directly in the App: view, correct, export, and delete it there. Permissions for Photos, Local Network, Face ID, and Notifications can be changed at any time in iOS Settings.

What we hold is limited to support correspondence, run numbers, the codes about Talk's answers, purchase records, and what you chose to share or send. You can ask us to access, correct, or delete what we hold about you at the address below, and we will respond as applicable law requires. You can delete what you shared yourself in Settings → Privacy & Data. Sharing a run and sharing anonymous usage statistics are optional: sharing a run is off unless you turn it on, and usage statistics are on unless you turn them off.

## Additional Information for Users in the United States

This section supplements the policy for residents of US states with privacy laws, to the extent those laws apply to us.

- **Personal information we collect:** support correspondence (contact details and message content); purchase records and an identifier from Apple, kept in a form that cannot be turned back into the original; run numbers and the codes about Talk's answers, which are tied to the purchase; words you sent under "What was missing?"; and, only if you switch sharing on, the text of a shared run and of what you asked in Talk. The content of a run or of Talk passes through our server to produce the result you asked for and is not kept by us.
- **Sources and purposes:** you and your iPhone, and Apple for purchases. We use this information to provide runs and Talk, check purchases, handle refunds, set prices, fix failures, and answer support requests.
- **Who receives it:** the service providers named in this policy (Cloudflare, OpenRouter, the AI model providers, Apple, Google for support email), acting for us or at your direction. Anonymous usage statistics (unless you turn them off) contain no identifiers and are not personal information.
- **Sale or sharing:** we do not sell personal information and do not share it for cross-context behavioral advertising, and have not in the preceding 12 months.
- **Sensitive personal information:** the contents of your messages and the pictures of a run are processed only to provide the feature you started, and are not used to infer characteristics about you. Face feature data stays on your iPhone and is not disclosed to us.
- **Your requests:** rights to know, access, correct, delete, and port apply to what we hold; email us. Your on-device data is under your direct control in the App. We will never discriminate against you for exercising a privacy right.
- **Third-party disclosures for direct marketing (California "Shine the Light"):** none.
- **Opt-out preference signals:** nothing is sold or shared, so there is nothing to opt out of.

## Additional Information for Users in Japan (日本のお客様へ)

This section supplements the policy under the Act on the Protection of Personal Information (個人情報保護法). A Japanese-language version of this section is published alongside the Japanese translation of this policy.

- **Business operator:** Ryuichi Sumida (individual). Address is provided without delay upon request.
- **Personal information we handle and its purpose of use:** (1) support correspondence, used solely to respond and to investigate the reported issue; (2) the content of a run or of Talk, used solely to produce the memories and answers you asked for, and not retained by us; (3) purchase records, an identifier from Apple in a form that cannot be turned back into the original, run numbers and the codes about Talk's answers, used to check purchases, give the free run once, handle refunds, set prices, fix failures, and learn which memories and answers are useful; (4) the text of a shared run and of what you asked in Talk, only if you switch sharing on, and words you sent under "What was missing?", used to find out what went wrong and to test improvements.
- **Provision to third parties and joint use:** no joint use, and no provision to third parties other than the companies named here. On the consent you give on the App's first screen, the content of a run and of Talk is provided, as far as needed to make what you asked for, to Cloudflare and OpenRouter (United States) and the AI model providers listed above. For some of them this is entrustment; others handle the content under their own terms, as third parties. Separately, support email is forwarded by Cloudflare and received and stored in Google's Gmail service.
- **Transfers outside Japan (Article 28):** a run and Talk send your content to these companies outside Japan on the consent you give on the App's first screen. All of them are based in the United States: Cloudflare, OpenRouter, OpenAI, Google, Microsoft, Anthropic, TypeSafe, and the companies that run DeepSeek V4.1 Flash, which our server limits to the companies listed under Our Server and AI Model Providers. Some of these companies, such as Cloudflare and Google, also run servers in other countries. Our server sends content to no company based in another country, and we update the list when a company is added or removed; before one is ever added, we will show you that country's name, its rules, and the measures the company takes, and ask for your consent again. The Personal Information Protection Commission has published a [survey of the United States' rules](https://www.ppc.go.jp/enforcement/infoprovision/laws/offshore_report_america/) (information as of October 2021). In short: the United States has no general federal privacy law; it has federal laws for particular fields such as communications, finance, and health, and state laws such as California's consumer privacy law. Like Japan, it takes part in the APEC Cross-Border Privacy Rules system, and the Commission states that roughly the same level of protection as in Japan can be expected in a participating economy. The survey lists no rule that requires personal information to be kept inside the country, and no rule that obliges companies to cooperate with government information gathering, of a kind that could seriously affect your rights. The rules may have changed since the survey. Each company handles content under the terms and privacy policy it publishes. We know of two main differences from what Japanese law asks of a business: some companies may keep content, for example to detect abuse, and some may use it to improve their own AI models. Beyond that we cannot give information on the measures each company takes, for these reasons: OpenRouter chooses the company that runs the model for each request, so when you consent it is not yet decided which company will handle your content; a run and Talk are processed as soon as you start them, so we cannot ask for consent after the company is chosen; and we have no contract of our own with these companies and no way to check each one's measures. If we become able to give this information later, we will give it on request at the contact address below. Unless you turn off anonymous usage statistics, TelemetryDeck GmbH (Germany) receives them; they contain no personal data.
- **Servers outside Japan contacted by your device:** our server on Cloudflare, Apple, and, unless you turn off anonymous usage statistics, TelemetryDeck GmbH in Germany, as described in Network Connections.
- **Requests regarding retained personal data:** we retain support correspondence, purchase records with run numbers and the codes about Talk's answers, what you shared, and words you sent under "What was missing?". Requests for disclosure, correction, suspension of use, or deletion, and complaints, are accepted at the contact address below, free of charge, after identity verification.
- **Governing language:** if the Japanese translation and this English policy differ, this English version prevails.

## Third-Party Services

Your use of Apple services is governed by Apple's Privacy Policy (https://www.apple.com/legal/privacy/). Our server runs on Cloudflare (https://www.cloudflare.com/privacypolicy/) and reaches AI models through OpenRouter (https://openrouter.ai/privacy). Support email is handled under Google's Privacy Policy (https://policies.google.com/privacy). Anonymous usage statistics, unless you turn them off, are processed by TelemetryDeck GmbH under its privacy policy (https://telemetrydeck.com/privacy/).

## Changes to This Policy

We may update this policy when the App changes. The current version is always available in Settings → Legal → Privacy Policy and at the published URL. If a change materially affects what leaves your device, we will show it in the App before it takes effect.

## Contact

Ryuichi Sumida
Email: support@nosmos.app
