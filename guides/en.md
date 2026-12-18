# Whisp visual guide

**English** · [Türkçe](tr.md) · [Español](es.md) · [Deutsch](de.md)

[← Back to overview](../README.md) · **[Download PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-en.pdf)** · Whisp 0.3.0

Follow an eight-step example from choosing a speech model to finding a decision in the archive.

> The meeting, AI responses and hardware specifications are examples. Whisp suggests English phrases with Turkish explanations and writes the recap in Turkish, regardless of the interface language.

Before you start, ask everyone for permission. Leave **System audio** on to include the other participants. It may also pick up sounds from other apps.

## 1. Choose your language

Whisp opens in Turkish on first launch. Choose **English** on the first card, then select **Next** to explore the nine-step tour. The tour shows you around without starting a recording.

<img src="../media/en/01-tour.png" width="624" alt="The first of nine tour cards highlights Settings and offers four interface languages.">

Choose **Skip** or press **Esc** to leave the tour. Select the **W** at the top left to replay it.

## 2. Download a Whisper model

Go to **Settings → Models → Whisper models → Browse**. Choose **Small**, select a **Multilingual** variant, then click **Download & use**. Whisp checks the download and activates the model.

<img src="../media/en/02-whisper.png" width="616" alt="The Whisper library recommends Small for this example device, with the multilingual variant selected.">

Set the meeting language separately under **Settings → Audio → Spoken language**, or leave it on **Auto-detect**.

## 3. Choose your assistant

Whisp defaults to **Codex CLI**. To use **Ollama** as shown, install it separately and download a local chat model. Under **Settings → Models**, choose **Ollama**, pick your model and click **Select model**.

<img src="../media/en/03-assistant.png" width="480" alt="The Models tab shows Ollama selected, two local models available and separate Fast and Smart model fields.">

You can also use the **Claude Code** CLI or connect an **API**. Whisper handles speech recognition independently of your assistant.

## 4. Label speakers on the call

Go to **Settings → Audio** and turn on **Speaker labels · pyannote**. Under that option, check **System audio** only and leave **Microphone** unchecked. Set **Performance** to **Automatic**.

<img src="../media/en/04-audio.png" width="452" alt="Audio settings with automatic performance and speaker labels enabled for system audio only.">

This labels speakers on the other side of the call. Your mic still appears as **You**. Click a speaker number in the transcript to add a name.

## 5. Give Whisp your meeting notes

With permission, leave **System audio** on and click **Start**. Use **Attach notes** to choose [pilot.md](pilot.md). Select **Enable**, then **Enable for this meeting**. Your assistant receives the full file and recent speech as text with each suggestion request.

<img src="../media/en/05-brief.png" width="624" alt="Whisp asks for permission to use pilot.md and recent conversation text with the local Ollama model.">

Use a UTF-8 Markdown file up to 32 KB. Attaching it alone leaves suggestions off. Whisp clears the attachment when the meeting ends.

## 6. Decide what to say next

Follow the **Live transcript** as the team plans a customer portal pilot. Whisp suggests an English question about reviewing support tickets on Monday and explains the idea in Turkish. Select **New suggestion** for another idea.

<img src="../media/en/06-live.png" width="624" alt="An English question about Monday’s support review and a Turkish explanation appear below the live transcript.">

Adapt the phrasing to your own words. Whisp never speaks or posts to the meeting chat on your behalf.

## 7. Review what the team decided

Select **End**, then **Summary** to get a Turkish recap. In this example, the team will invite 20 customers to the portal on Friday. You’ll review support tickets on Monday and share what you find.

<img src="../media/en/07-summary.png" width="624" alt="The Turkish recap lists the Friday invitations and your Monday follow-up on support tickets.">

The recap stays in your chat. Ask a follow-up question there to check who owns a task or which decisions are still open.

## 8. Find the original wording

Open **Meetings** from the clock icon and select **Customer portal pilot**. Search for “Friday” in the transcript on the right. Choose **Add to chat** to quote a line or **Export** to save the full transcript as a .txt file.

<img src="../media/en/08-archive.png" width="900" alt="The selected meeting shows two matches for Friday, with Add to chat beside a line and Export at the top.">

The assistant receives the quote when you send your question. Try asking, “Was Friday a suggestion or a firm commitment?”

## More about using Whisp

### Where your meeting history lives

Whisp keeps timestamped transcripts of your last 50 meetings on your computer. The unencrypted SQLite database whisp-local.sqlite3 also holds settings and a separate chat history. The meeting archive contains no audio recordings.

### Automatic notes in English

Turn on **Settings → Models → Create meeting notes automatically** to get English notes with decisions, tasks and follow-ups. Whisp requests them from your selected assistant when a meeting with at least four transcript segments ends. This option is off by default.

### Summarizing an older meeting

**Summary** uses the current meeting or the one you just ended in the same session. For an older meeting, open it in **Meetings**, select **Export** and paste the relevant text from the .txt file into chat. Ask for a recap or a list of decisions. Split long transcripts into sections if needed.

### What your assistant receives

With Whisper and a local Ollama model installed, transcription, suggestions and summaries can run offline. Online providers may receive transcript excerpts, attached notes or screenshots, depending on the feature. Summaries and automatic notes can send the full transcript. Get permission before transcribing or sharing a conversation.

### Permissions on macOS

Move Whisp to Applications and open it from there. Allow microphone and screen recording access, then return to Whisp to recheck permissions. If access still looks blocked, choose **Show in Finder** and make sure the running copy matches the one in System Settings.

### Quitting Whisp

Select **End** first so Whisp can finish transcribing the last few words. Click **×** at the top right or choose **Quit Whisp** from the menu to close the app. Choosing **Hide** keeps the meeting running.

---

[← Back to overview](../README.md) · [Download PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-en.pdf)
