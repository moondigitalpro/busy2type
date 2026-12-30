<img src="icon.png" width="96" height="96" alt="">

# busy2type

Dictation for the Mac. Hold Fn, speak as you normally do, and get clean text without the ums and false starts.

**[Download Busy2Type.dmg](https://github.com/moondigitalpro/busy2type/releases/latest/download/Busy2Type.dmg)**
<br>macOS 14 or later, Apple silicon and Intel

[На русском](README.ru.md)

![busy2type for macOS: dictation history and settings](screenshot.webp)

## What it does

- **Types where the cursor is.** Hold Fn in any app, speak, let go. A double tap on Fn keeps listening without holding, Esc cancels. You can choose another key.
- **Cleans up speech.** Ums, repeats and stutters go away, punctuation appears. If you say “Tuesday, no, Thursday at three”, the text says Thursday at three.
- **Edits by voice.** Select some text, hold the key and say what to do with it: make it shorter, fix the grammar, translate.
- **Adapts to the app.** One tone for email, another for chat. You can set your own rules.
- **Knows your words.** Add names and terms to the dictionary, and phrases that expand into longer text.
- **Takes meeting notes.** Notetaker records your microphone and the sound of the call, and turns them into text and a summary.

## Cloud or offline

You choose what recognises speech and what cleans up the text:

- **Cloud:** Groq, OpenAI or another service, with your own API key. Recordings and text go straight to the service you chose.
- **On the Mac:** Apple’s speech recognition, TinyASR (about 40 MB per group of languages) or whisper.cpp. For the clean‑up there are built‑in rules or a local model in Ollama. Speech and text stay on the Mac.

## Installing

1. Open the DMG and drag Busy2Type to Applications.
2. Open Busy2Type. macOS will block it the first time, because the app is not signed with an Apple developer certificate.
3. Close that message, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Busy2Type.
4. Allow **Microphone**, to hear you, and **Accessibility**, to notice the key and paste the text. The app shows where.

If Fn opens the emoji picker, go to **System Settings → Keyboard** and set the 🌐 key to **Do Nothing**.

Later versions install from the app itself. The interface is mostly in English, some parts are in Russian.

## Questions

[hello@moondigital.pro](mailto:hello@moondigital.pro)

[Moon Digital Limited, Hong Kong](https://moondigital.pro/work/busy2type/)

<sub>Uses the [TinyASR](https://github.com/dkaraush/tinyasr) speech library under the Apache 2.0 license.</sub>
