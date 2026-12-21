# Whisp visual guide

**English** · [Turkish](tr.md)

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

## 6. Prepare the meeting

Ask everyone for permission first. Before you click **Start**, the panel shows **For this meeting**. In **Attach notes**, click **Choose file** and pick [pilot.md](pilot.md). Then turn on **Auto suggestions**. The text under the switch says what the assistant receives. Turning it on gives permission for this meeting.

<img src="../media/en/05-brief.png" width="624" alt="The screen before the meeting starts. pilot.md is attached, and Auto suggestions and System audio are on.">

The assistant receives the entire file and recent transcript text with each suggestion request. Use a UTF-8 Markdown file up to 32 KB. When the meeting ends, Whisp removes the attachment and turns suggestions off.

## 7. Turn on live translation

On the same screen, turn on **Live translation**. Check the language and assistant, then choose **Enable for this meeting**. Only new, finalized lines go to the assistant for translation.

<img src="../media/en/05-consent.png" width="624" alt="Under the Live translation switch, the prompt shows Turkish as the target language and Ollama as the local assistant.">

During the meeting, **Translate** in the top row does the same. Translation and suggestions require separate permission. Translations disappear when you turn translation off or end the meeting. They stay out of the archive.

## 8. Decide what to say next

Click **Start**. The transcript fills most of the panel, with Turkish translations below the English lines. The card at the bottom shows the latest suggestion. With **Automatic** replies, Whisp explains the idea in Turkish and suggests an English question about reviewing support tickets on Monday.

<img src="../media/en/06-live.png" width="624" alt="English conversation with Turkish translations, and a card with a Turkish explanation and a suggested English question about Monday’s support review.">

Select **New suggestion** for another idea. The card shows one output at a time. Use its arrows to go back to earlier suggestions and answers. A long answer makes the card taller and leaves the last transcript lines in view. If it still doesn’t fit, the window extends to the bottom of the screen. **Collapse** shrinks the card to two lines. Whisp leaves it to you to speak or post a message in the meeting.

## 9. Review what the team decided

While the meeting runs, **Summarize so far** puts a recap in the card. When it’s over, click **End**. Open **Meetings** with the clock icon and choose **Generate with AI** on the **Summary** tab. The team will invite 20 customers on Friday, and you’ll review support tickets on Monday.

<img src="../media/en/07-summary.png" width="900" alt="The Summary tab of the Meetings window lists the summary, key points, decisions and action items in Turkish.">

With **AI reply language** on **Automatic**, the summary is in Turkish. Meetings with a summary show **Summary ready** in the list. To save the summary as a PDF, use the **Export** menu.

## 10. Find the original wording

**Meetings** opens on the **Transcript** tab. Select **Customer portal pilot** and search for “Friday” to see two matches. Hover over a line and click **Add to chat** to quote it.

<img src="../media/en/08-archive.png" width="900" alt="The Transcript tab highlights both matches for Friday, with the Export menu and Add to chat.">

The assistant receives the quote when you send your question. Use the menu next to the search box to show only your lines or only the other side. **Export → Full transcript** saves the original transcript as a .txt file without live translations. **Detach**, **Practice**, **Archive** and **Delete** are in the **…** menu at the top.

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

Select the meeting in **Meetings** and click **Generate with AI** on the **Summary** tab. The assistant may receive the entire transcript. The summary is saved with the meeting, and **Regenerate** updates it. For a meeting that’s still running, use **Summarize so far** in the panel.

### What your assistant receives

Whisper transcribes audio locally. With a local Ollama model, translation, suggestions and summaries can also run offline. An online assistant receives new finalized lines for live translation and the full attached agenda for suggestions. Summaries and automatic notes may send the entire transcript. Get permission before transcribing or sharing a conversation.

### Permissions on macOS

Move Whisp to Applications and open it from there. Allow microphone and screen recording access, then return to Whisp to recheck permissions. If access still looks blocked, choose **Show in Finder** and make sure the running copy matches the one in System Settings.

### Quitting Whisp

Select **End** first so Whisp can finish transcribing the last few words. To close the app, choose **Quit Whisp** from the **…** menu in the toolbar. Focus mode, opacity and the notes file are in the same menu. **Collapse panel** keeps the meeting running.

---

[← Back to overview](../README.md) · [Download PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-en.pdf)
