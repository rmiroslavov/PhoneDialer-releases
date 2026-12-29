# PhoneDialer

A phone app for Android that brings calls, contacts, messages and notes together. Free, without ads and without an account.

> **[Download the newest version](../../releases/latest)**. Only download PhoneDialer from this page.

PhoneDialer is free. If you like it, you can support it with a coffee: [ko-fi.com/rmiroslavov](https://ko-fi.com/rmiroslavov). The app itself asks for one at most every three months, on a small card in your call list, and never again if you tap "Don't ask again".

## What it does

- **Calls:** full-screen pictures of callers, one line per person, calls from WhatsApp, Viber, Telegram and Signal in the same history, and a list of missed calls you still have to return.
- **Contacts:** finds duplicates, looks for missing pictures, searches in any alphabet (*georgi* finds Георги).
- **Messages:** sorts your SMS into people, codes, deliveries, banks and offers, and warns about links that pretend to be a courier or a bank. Your SMS app stays your main one.
- **Recording and transcripts (optional):** records calls through the microphone and turns them into searchable text, on the phone itself. The other person is clear on speakerphone and faint on the earpiece.
- **Unknown callers:** a warning for numbers on spam lists, for numbers that can't exist and for official advertising numbers, and you choose whether they ring or are blocked. The type, town and country of a number are shown without going online. Numbers that differ only at the end can be blocked together, and you see beforehand which past calls that would have stopped.
- **Emergency calls:** when you call 112 or another emergency number, a screen shows your location, a text to read out or have spoken in the language of the country, and your medical information. If you switch it on, your emergency contacts get a message with your location. There is a practice mode.
- **Before you call:** asks when a number can't exist or a digit seems to be missing, and repairs numbers written like +44 (0)20….
- **Notes, reminders and statistics** for everybody you talk to, also for numbers you haven't saved.
- **Languages:** English, Bulgarian, German, Spanish, French, Italian, Greek and Russian.

## What you need

Android 10 or newer on a phone with a 64-bit ARM processor. For transcripts, Android's own speech recognition is used where it knows the language. Other languages, Bulgarian for example, need a one-time download of 874 MB and a fairly recent phone.

It has been tested mostly on a Samsung Galaxy S24 Ultra. If something is wrong on your phone, please [tell us](../../issues/new/choose).

## Installing

1. Open the [newest version](../../releases/latest) on your phone and download `PhoneDialer-….apk`.
2. Open the file. Android asks whether your browser may install apps; allow it.
3. Open PhoneDialer and follow the steps. You can switch back to your old phone app at any time, and your contacts and history stay in Android.

Android is careful with apps from outside its store:

- It may show a warning, or ask for more steps, depending on your country and Android version.
- **Google Play Protect** doesn't know PhoneDialer yet and may suggest a scan. Choose **Scan app**; Google then checks the file. The same can happen with an update.
- On Android 13 and newer it can say **"Restricted setting"** when PhoneDialer asks to be the phone app, to read notifications or to use accessibility. Then open Android's Settings › Apps › PhoneDialer, tap **⋮** at the top right and choose **Allow restricted settings**. This is needed once.

## Updates

The app looks once a day for a new version on this page and tells you. You decide when to install it, under **Settings › Updates**, after reading what is new; the first time Android asks you to allow it. Your data stays, and nothing is ever installed by itself or during a call. You can choose between:

| Channel | For whom |
|---|---|
| **Stable** | everybody. Finished versions |
| **Release candidates** | the curious. The same versions some days earlier, marked "Pre-release", to find the last mistakes |

You can change the channel at any time. From a release candidate you move to the next stable version as soon as it is newer.

### Is my file the real one?

Every release has a file ending in `.sha256` with the checksum of the APK. The app is signed with a certificate that has this SHA-256 fingerprint:

```
34:D4:02:E5:E0:AA:83:9B:2F:96:11:C7:B0:D3:D0:F2:5A:FE:3A:75:AE:4D:A1:6C:CC:1D:CC:AA:BF:E6:09:3A
```

Android only installs an update signed with the same certificate.

## Privacy

Your calls, messages, notes and recordings stay on your phone. There are no ads, no analytics and no account, and nothing is sent to the developer unless you send feedback yourself.

The app goes online only for:

- **spam lists**, which it downloads. The numbers that call you are not sent;
- **updates**: once a day it asks this page for the newest version. Nothing about you is sent, and you can turn it off;
- **the speech model**, downloaded once from Hugging Face if you ask for it;
- **the Telegram or web caller lookup**, if you set one up. These send the number being looked up.

Your location is only used on the emergency screen, and only goes to your emergency contacts if you set that up.

It asks for a lot of access because a phone app needs it: calls, contacts, SMS, microphone. Everything optional can be refused, and the app works without it.

## Recording calls and the law

In many countries you have to tell the other person, or ask them, before you record. Recording is off until you turn it on. You are responsible for following the law where you live.

## Feedback

In any language, whichever way you prefer:

- **In the app:** Settings › Send feedback. It prepares a mail that you can read before you send it.
- **By mail:** phonedialer.snore601@aleeas.com
- **In public:** [open an issue](../../issues/new/choose). Everybody can read it, so please leave out phone numbers, names and messages.

## License

Free to use, not open source: see [LICENSE.md](LICENSE.md). PhoneDialer is built with open source projects, listed with their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

WhatsApp, Viber, Telegram, Signal, Messenger, Instagram, Google, Samsung and other names belong to their owners. PhoneDialer is not connected with or approved by them.
