<p align="center"><img src="media/icon.png" width="80" alt="Whisp"></p>
<h1 align="center">Whisp</h1>
<p align="center">Follow a meeting in real time and find the words to join in.</p>
<p align="center"><a href="https://github.com/kadrab/whisp-releases/releases/latest"><strong>Download the latest release</strong></a> · <a href="README.md">Türkçe</a> · <a href="https://github.com/kadrab/whisp-releases/releases">All releases</a></p>

Whisp transcribes speech on your computer. Add an optional Markdown brief and ask your chosen assistant for a suggestion in English with a short explanation in Turkish. Whisp never speaks or posts to the meeting on your behalf. The interface is primarily in Turkish.

## Download Whisp 0.3.0

| Platform | Download |
| --- | --- |
| macOS 13 or later · Apple Silicon | [ZIP for Apple Silicon](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-macOS-arm64.zip) |
| macOS 13 or later · Intel | [ZIP for Intel](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-macOS-x64.zip) |
| Windows · x64 | [Setup EXE](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-Windows-x64-Setup.exe) |
| Linux · x64 | [AppImage](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-Linux-x64.AppImage) |
| Debian and Ubuntu · amd64 | [DEB package](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-Linux-amd64.deb) |

[SHA-256 checksums](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/SHA256SUMS.txt) · [Release notes](https://github.com/kadrab/whisp-releases/releases/tag/v0.3.0)

The Mac builds are ad-hoc signed and have not been notarized by Apple. The Windows installer is unsigned. Your operating system may block these files. Windows and Linux packages have not been run on their target operating systems.

## First meeting

1. Open **Ayarlar → Modeller** and download a multilingual Whisper model. Model weights are downloaded separately.
2. Choose Codex CLI (default), Claude CLI, local Ollama or a direct API connection. Install and sign in to your chosen CLI separately.
3. Select **Başlat** to listen. Turn on system audio to include other speakers. This can capture other apps too. Obtain permission before recording or sharing meeting content.
4. Select **Not ekle** to attach an optional Markdown brief. Automatic suggestions start off for every meeting.

<p align="center"><img src="media/whisp-panel.png" width="500" alt="A sample meeting transcript, English suggestion and Turkish explanation"></p>

## Privacy and source

Whisper processes audio locally. Meeting and chat history stay on this computer. Depending on the features you enable, an online assistant can receive text, a meeting brief or a screenshot. Downloading a model requires internet access. Test screen sharing protection with your meeting software before relying on it.

Whisp is distributed under [GPL-3.0-or-later](LICENSE). [Application source and build instructions](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-source.zip) · [License notices](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-licenses.zip)

GitHub’s automatic **Source code** links contain the files for this download page. Use **Whisp-0.3.0-source.zip** to build the application.
