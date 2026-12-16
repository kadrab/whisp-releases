<p align="center"><img src="media/icon.png" width="80" alt="Whisp"></p>
<h1 align="center">Whisp</h1>
<p align="center">Find the words to join in. Come back to what the team decided.</p>
<p align="center"><a href="https://github.com/kadrab/whisp-releases/releases/latest"><strong>Download the latest release</strong></a> · <a href="README.md">Türkçe</a> · <a href="https://github.com/kadrab/whisp-releases/releases">All releases</a></p>

Whisp is a desktop assistant for people who follow meetings in English and want support in Turkish. Read a live transcript, get a suggested way to contribute in English, then turn the conversation into a Turkish recap. You can search your meeting history on your own computer. The interface is primarily in Turkish.

**Speech recognition, suggestions and summaries can all run on your computer** with Whisper and a local Ollama model.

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

## During a meeting

**Give the assistant some context.** Suppose your team is planning a customer portal launch. Use **Not ekle** to attach a Markdown brief with the goal, support capacity and questions you want to resolve. The assistant uses the brief and recent conversation to suggest what you could say next.

**Follow both sides.** Select **Başlat** to listen to your microphone. Enable **Sistem sesi** for the other side of the call. Each line has a timestamp and a channel label, **Sen** (you) or **Karşı taraf** (the other side). Whisp does not distinguish individual speakers on the same channel.

**Join the conversation.** When someone asks whether the portal can launch for everyone on Friday, you might see this suggestion with a short explanation in Turkish.

> Önce küçük bir grupla başlayıp destek ihtiyacını ölçmeyi öner.
>
> “Could we start with a smaller group and see how much support people need?”

Select **Yeni öneri** for another idea. With system audio enabled, select **Bu toplantı için aç** for automatic suggestions. This permission resets for each meeting. Whisp never speaks or posts to the meeting on your behalf.

<p align="center"><img src="media/whisp-panel.png" width="500" alt="A sample meeting transcript, English suggestion and Turkish explanation"></p>

## After a meeting

### Turkish recaps and follow-up notes

Select **Özet** on the main panel during a meeting or just after ending it in the same session. The assistant uses the transcript to summarize topics, questions, commitments and open issues in Turkish. The recap stays in your chat history.

For example, you can ask a follow-up question.

> Who agreed to do what by Friday? List tasks that still need an owner or a deadline separately.

For automatic notes, enable **Ayarlar → Modeller → Toplantı notlarını otomatik oluştur**. When a meeting with at least four transcript segments ends, Whisp asks the selected assistant for English notes covering the summary, key points, decisions, action items and follow-ups. Whisp stores the notes locally with the meeting. This option is off by default. With Ollama selected, the assistant can also draw on up to three recent meeting summaries for context.

### Find a previous conversation

Select the clock icon to open **Toplantılar**. Whisp keeps **timestamped text transcripts of the last 50 meetings** on your computer. The archive does not store audio recordings. Chat history is kept separately.

- **Search and filter.** Look up “pilot” across meeting titles and transcripts, then filter the selected meeting to show only the other side of the conversation.
- **Ask about a quote.** Select a line or phrase and choose **Sohbete ekle**. Ask “Did they commit to a date, or was it a suggestion?” The quote is used when you send the question.
- **Summarize an older meeting.** Selecting an archived meeting does not change which meeting the main **Özet** button summarizes. Choose **Dışa aktar** to save a `.txt` transcript with timestamps and speaker labels. Paste the relevant text into chat and ask for decisions and next steps. Split longer transcripts into sections to fit your model’s context window.

## Local models and privacy

| Choice | Where processing happens |
| --- | --- |
| **Whisper** | Speech is transcribed on your computer. Download a multilingual model under **Ayarlar → Modeller** for English and Turkish. Try a smaller model such as Base or choose Large v3 Turbo if your device can run it comfortably. |
| **Whisper + Ollama** | Choose an installed local Ollama chat model to keep transcription, suggestions, chat and summaries on your device. These features can work offline once the required models are installed. |
| **Codex CLI, Claude CLI or an API** | Speech recognition stays local. Depending on the feature, the provider may receive transcript text, a brief, a quote or a screenshot. Recaps and automatic notes can send the entire meeting transcript. |

Codex CLI is the initial selection. Install CLI tools or Ollama separately. Sign in to the appropriate account for an online CLI. Whisper model weights are downloaded separately and require internet access for the initial download.

**Where are the records?** Whisp stores transcripts, meeting notes, chats and settings in `whisp-local.sqlite3` in the application’s user data folder. The database is unencrypted. System audio can include other apps. Obtain permission before recording or sharing content. Test screen sharing protection with your meeting software.

## Source and license

Whisp is distributed under [GPL-3.0-or-later](LICENSE). [Application source and build instructions](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-source.zip) · [License notices](https://github.com/kadrab/whisp-releases/releases/download/v0.3.0/Whisp-0.3.0-licenses.zip)

GitHub’s automatic **Source code** links contain the files for this download page. Use **Whisp-0.3.0-source.zip** to build the application.
