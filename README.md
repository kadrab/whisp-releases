# Whisp

Whisp transcribes meetings on your computer. If you’re listening in English but would rather read along in Turkish, Whisp can put a translation under each line. You can still ask for a suggested reply in English.

**[Download](#download)** · [Walk through a sample meeting](guides/en.md) · [Report a problem](https://github.com/kadrab/whisp-releases/issues/new/choose)

<img src="media/en/06-live.png" width="460" alt="Sample meeting in Whisp. An English proposal to invite 20 customers on Friday appears with a Turkish translation and a suggested follow-up question in English.">

## Download

**Whisp 0.4.0** is free to use. You’ll download a speech model the first time you set it up. You don’t need a Whisp account or an AI provider to transcribe a meeting.

| Your computer | Installer |
| --- | --- |
| macOS 13 or later | [Apple silicon](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/Whisp-0.4.0-macOS-arm64.zip) · [Intel](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/Whisp-0.4.0-macOS-x64.zip) |
| Windows, x64 | [Setup.exe](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/Whisp-0.4.0-Windows-x64-Setup.exe) |
| Linux, x64 | [AppImage](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/Whisp-0.4.0-Linux-x64.AppImage) · [Debian / Ubuntu package](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/Whisp-0.4.0-Linux-amd64.deb) |

The Mac builds are ad hoc signed and Apple hasn’t notarized them. The Windows installer is unsigned. Only the Apple silicon build has had a full desktop test. See the [release notes](https://github.com/kadrab/whisp-releases/releases/tag/v0.4.0) and [SHA-256 checksums](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/SHA256SUMS.txt).

## Try it on your own first

1. Choose your interface language on the first tour card. A fresh install opens in English.
2. In **Settings → Models → Whisper models → Browse**, choose a multilingual model and click **Download & use**.
3. Turn **System audio** off for this test. Click **Start** and say “Let’s invite 20 customers on Friday.” Click **End** when you see the sentence.
4. Open **Meetings** with the clock icon and search for “Friday”. You can export the original transcript as a text file.

For live translation, choose an assistant and set **Translation language** and **AI reply language** separately in **Settings → Audio → Languages**. Before you click **Start**, turn on **Live translation**. During a meeting, **Translate** does the same. You can leave suggestions off. [See the steps with screenshots](guides/en.md#3-choose-your-assistant).

## What happens to your meeting?

- **Audio and transcripts.** Whisper processes audio locally. Whisp saves the original text of your last 50 meetings in an unencrypted database on your computer. The archive doesn’t keep audio or live translations.
- **Optional AI features.** You can run a local Ollama model offline after downloading the models. If you choose an online assistant, it receives the text it needs for each request. A summary may include the whole transcript. Slide tracking can send screenshots. Provider fees may apply.
- **Other participants.** Ask before transcribing or sharing a conversation. System audio can pick up other apps too.

## Help improve Whisp

If a speaker label is wrong or captions fall behind, tell me what you tried and which model you used. A short, made-up example helps me reproduce it without seeing anyone’s meeting. [How to contribute](CONTRIBUTING.md) · [Report a security issue privately](SECURITY.md)

The illustrated guide is also available in [Turkish](guides/tr.md).

## Source and license

This repository hosts downloads and documentation. **There is no source archive for 0.4.0.** The [source archive](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-source.zip) belongs to an earlier **0.3.0** build. It does **not** contain the changes in the 0.4.0 installers. GitHub’s automatic source archives contain this download repository.

[GPL-3.0-or-later](LICENSE) · [Third-party notices](https://github.com/kadrab/whisp-releases/releases/download/v0.4.0/Whisp-0.4.0-licenses.zip)
