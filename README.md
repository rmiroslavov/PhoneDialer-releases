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
3. Open PhoneDialer and follow the steps. The app checks what Android has to allow, says what each thing is good for, and shows you where to switch it on. You find the same list later under **Settings › Setup check**.

You can switch back to your old phone app at any time, and your contacts and history stay in Android.

### If Android stops you

Android is careful with apps that don't come from its store, and most careful with apps that read messages or notifications. A phone app like this one does both, so you may meet one of these:

| What Android says | What to do |
|---|---|
| **"Scan app"** or that Google doesn't know the app | Choose **Scan app**. Google checks the file, and the installation goes on. |
| **"App blocked to protect your device"** (Google Play Protect) | In some countries Google blocks such apps when they come from a browser, a messenger or a file manager, and offers no way around it on that screen. See below. |
| **"Restricted setting"**, or that the app was denied access | Open Android's Settings › Apps › PhoneDialer, tap **⋮** at the top right and choose **Allow restricted settings**. Then try again in PhoneDialer. You need this once. The entry only appears after Android has blocked something. |

**When Google Play Protect blocks the installation, or an update inside the app,** you have two ways:

- **With a computer (Play Protect stays on):** switch on *USB debugging* in the phone's developer options, connect the phone and run `adb install PhoneDialer-….apk`. `adb` is part of Google's [platform tools](https://developer.android.com/tools/releases/platform-tools). Switch USB debugging off again afterwards.
- **Without a computer:** open the Play Store, tap your picture › **Play Protect** › ⚙, switch off **Scan apps with Play Protect**, install PhoneDialer, and **switch it on again right away**. Your phone is less protected in the meantime, so install nothing else, and only do this with the file from this page. You can [check the file](#is-my-file-the-real-one) first.

If you are not comfortable with either, please don't install the app. The warning is there for good reasons, and you can't see from the outside that this app is harmless.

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
