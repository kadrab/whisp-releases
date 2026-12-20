# Whisp visual guide

**English** · [German](de.md) · [Spanish](es.md) · [French](fr.md) · [Turkish](tr.md)

[← Back to overview](../README.md) · **[Download PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-en.pdf)** · Whisp 0.3.0

Did the team agree to invite everyone on Friday, or just the first 20 customers? Follow this sample call from setup to the moment you check the original wording.

> The meeting, AI responses and device specifications are examples. The team speaks English. Translations appear in Turkish, and the assistant uses each feature’s default language.

Before you start, ask everyone for permission. Leave **System audio** on to include the other participants. It may also pick up sounds from other apps.

## 1. Choose your interface language

Whisp opens in Turkish the first time. Choose **English** on the first card, then select **Next** to explore the nine-step tour. The tour shows you around without starting a recording.

<img src="../media/en/01-tour.png" width="624" alt="The first of nine tour cards highlights Settings and shows the interface language selector.">

Choose **Skip** or press **Esc** to leave the tour. Click the **W** at the top left to replay it.

## 2. Download a Whisper model

Open **Settings → Models → Whisper models → Browse**. Select **Small**, choose a **Multilingual** variant and click **Download & use**. Whisp checks the file and activates the model.

<img src="../media/en/02-whisper.png" width="616" alt="The Whisper library shows Small with a multilingual variant selected and the download button available.">

Whisper automatically detects the language of your microphone and system audio. Models with .en in their names recognize English only.

## 3. Choose your assistant

You can skip this step if you only want a transcript. Translation, suggestions and summaries need an assistant. Whisp starts with **Codex CLI** selected. To use **Ollama** as shown, install it separately and download a local chat model. Under **Settings → Models**, choose **Ollama**, pick your model and click **Select model**.

<img src="../media/en/03-assistant.png" width="480" alt="Ollama is selected in Models, with two local chat models and separate Fast and Smart settings.">

You can also use **Claude Code** via its CLI or connect an **API**. The same assistant handles translations, suggestions and summaries.

## 4. Set two language preferences

In **Settings → Audio → Languages**, set **Translation language** to **Turkish**. Leave **AI reply language** on **Automatic** and click **Done**. You’ll turn on translation during the meeting.

<img src="../media/en/04-languages.png" width="480" alt="The Languages tab shows Turkish for live translations and Automatic for AI replies.">

Each list offers 100 languages. Choose them independently, or keep **Automatic** for replies to use each feature’s default.

## 5. Label speakers on the call

Open **Settings → Audio → Transcript** and enable **Speaker labels · pyannote**. Under that option, check **System audio** only. Leave **Microphone** unchecked.

<img src="../media/en/04-audio.png" width="480" alt="The Transcript tab shows speaker labels enabled for system audio only.">

Whisp numbers the voices on the other side of the call. Click a number in the live transcript to add a name. Your microphone still appears as **You**.

## 6. Share your agenda

Click **Start**, then **Attach notes** and choose [pilot.md](pilot.md). Select **Enable**, then **Enable for this meeting**. The assistant receives the entire file and recent transcript text with each suggestion request.

<img src="../media/en/05-brief.png" width="624" alt="Whisp asks permission to use pilot.md and recent transcript text for suggestions from Ollama.">

Use a UTF-8 Markdown file up to 32 KB. Attaching it alone leaves suggestions off. Whisp clears the attachment when the meeting ends.

## 7. Turn on live translation

In the live panel, click **Translate**. Check the language and assistant, then choose **Enable for this meeting**. Only new, finalized lines go to the assistant for translation.

<img src="../media/en/05-consent.png" width="624" alt="The translation prompt shows Turkish as the target language and Ollama as the local assistant.">

Translation and suggestions require separate permission. Translations disappear when you turn translation off or end the meeting. They stay out of the archive.

## 8. Decide what to say next

In **Live transcript**, Turkish translations appear below the English lines. With **Automatic** replies, Whisp explains the idea in Turkish and suggests an English question about reviewing support tickets on Monday.

<img src="../media/en/06-live.png" width="624" alt="English conversation with Turkish translations, a Turkish explanation and a suggested English question about Monday’s support review.">

Select **New suggestion** for another idea. Whisp leaves it to you to speak or post a message in the meeting.

## 9. Review what the team decided

Click **End**, then **Summary** in the same session. With **AI reply language** on **Automatic**, the recap is in Turkish. The team will invite 20 customers on Friday, and you’ll review support tickets on Monday.

<img src="../media/en/07-summary.png" width="624" alt="The Turkish recap lists Friday’s invitations to the customer portal and Monday’s review of support tickets.">

The recap stays in your chat. Ask a follow-up question to check who owns a task or which decisions are still open.

## 10. Find the original wording

Click the clock to open **Meetings**. Select **Customer portal pilot** and search the transcript for “Friday” to see two matches. Click **Add to chat** to quote a line or **Export** to save the transcript as a .txt file.

<img src="../media/en/08-archive.png" width="900" alt="The selected Customer portal pilot transcript shows two matches for Friday, with options to quote or export.">

The assistant receives the quote when you send your question. Try asking, “Was Friday a suggestion or a firm commitment?”

## More audio settings

### Adjust performance

In **Settings → Audio → Performance**, keep **Automatic** selected. If transcription falls behind, Whisp reduces previews first, then speaker analysis. Voice comparisons run on your device.

<img src="../media/en/performance.png" width="480" alt="The Performance tab shows the automatic profile, preview settings and processor options.">

### Control slide sharing

In **Settings → Audio → Slides**, enable **Track slides** only with permission. When the screen changes, your assistant may receive a screenshot and recent transcript text. Adjust the frequency under **Check interval (ms)**.

<img src="../media/en/slides.png" width="480" alt="The Slides tab shows the tracking switch and the interval between screen checks.">

## More about using Whisp

### What stays on your computer

Whisp stores timestamped transcripts of your last 50 meetings in whisp-local.sqlite3, an unencrypted database on your computer. Chats are separate. Only the original transcript goes into the archive and text exports. Whisp keeps translations in memory temporarily and stores no audio in the archive.

### Automatic meeting notes

Turn on **Settings → Models → Create meeting notes automatically**. When a meeting with at least four transcript segments ends, Whisp asks your assistant for notes on decisions, tasks and follow-ups. With **AI reply language** set to **Automatic**, these notes are in English. Choose a specific language to use it for both notes and summaries.

### Summarizing an older meeting

**Summary** uses the current meeting or the one you just ended in the same session. For an older meeting, open it in **Meetings**, select **Export** and paste the relevant text from the .txt file into chat. Ask for a recap or a list of decisions. Split long transcripts into sections if needed.

### What your assistant receives

Whisper transcribes audio locally. With a local Ollama model, translation, suggestions and summaries can also run offline. An online assistant receives new finalized lines for live translation and the full attached agenda for suggestions. Summaries and automatic notes may send the entire transcript. Get permission before transcribing or sharing a conversation.

### Permissions on macOS

Move Whisp to Applications and open it from there. Allow microphone and screen recording access, then return to Whisp to recheck permissions. If access still looks blocked, choose **Show in Finder** and make sure the running copy matches the one in System Settings.

### Quitting Whisp

Select **End** first so Whisp can finish transcribing the last few words. Click **×** at the top right or choose **Quit Whisp** from the menu to close the app. Choosing **Hide** keeps the meeting running.

---

[← Back to overview](../README.md) · [Download PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-en.pdf)
