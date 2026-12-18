# Whisp in Bildern

[English](en.md) · [Türkçe](tr.md) · [Español](es.md) · **Deutsch**

[← Zurück zur Übersicht](../README.de.md) · **[PDF herunterladen](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-de.pdf)** · Whisp 0.3.0

Begleite ein Team beim Pilotstart seines Kundenportals. In acht Schritten lernst du Whisp von der Einrichtung bis zur Suche im Archiv kennen.

> Das Meeting, die KI-Antworten und die Geräteangaben sind Beispiele. Unabhängig von der App-Sprache erhältst du englische Formulierungen mit türkischen Erklärungen und eine Zusammenfassung auf Türkisch.

Hol vor dem Mitschreiben die Zustimmung aller Beteiligten ein. Lass **Systemaudio** für die Gegenseite eingeschaltet. Auch andere Apps können darüber zu hören sein.

## 1. Die Sprache der App wählen

Beim ersten Start führt dich Whisp in neun Schritten durch die App. Wähle auf der ersten Karte **Deutsch**. Mit **Weiter** und **Zurück** erkundest du die Funktionen, ohne eine Aufnahme zu starten.

<img src="../media/de/01-tour.png" width="624" alt="Erste Karte der Whisp-Tour mit der Sprachauswahl und den Schaltflächen zur Navigation.">

Mit **Esc** verlässt du die Tour. Klicke oben links auf das **W**, um sie erneut zu starten.

## 2. Ein Whisper-Modell laden

Öffne **Einstellungen → Modelle → Whisper-Modelle → Ansehen**. Wähle bei **Small** die Variante **Mehrsprachig** und klicke auf **Laden und nutzen**. Whisp prüft die Datei und aktiviert das Modell.

<img src="../media/de/02-whisper.png" width="616" alt="Whisper-Modellbibliothek mit der mehrsprachigen Variante von Small und der Schaltfläche zum Laden.">

Die Sprache des Meetings stellst du unabhängig von der App-Sprache unter **Einstellungen → Audio → Gesprochene Sprache** ein.

## 3. Den Assistenten auswählen

Installiere Ollama und lade ein lokales Chatmodell herunter. Öffne **Einstellungen → Modelle**, wähle **Ollama** und dein Modell aus und klicke auf **Modell wählen**. Voreingestellt ist **Codex CLI**.

<img src="../media/de/03-assistant.png" width="480" alt="Modelleinstellungen mit Ollama als ausgewähltem Assistenten und Feldern für die Chatmodelle.">

Whisper wandelt Sprache in Text um. Für Vorschläge und Zusammenfassungen kannst du auch **Claude Code** per CLI oder eine **API** wählen.

## 4. Stimmen im Transkript zuordnen

Aktiviere unter **Einstellungen → Audio** die **Sprecherzuordnung · pyannote**. Wähle nur **Systemaudio**, um die Stimmen der Gegenseite zu unterscheiden. Lass **Leistung** auf **Automatisch**.

<img src="../media/de/04-audio.png" width="452" alt="Die Sprecherzuordnung ist nur für das Systemaudio aktiv, die Leistung passt sich automatisch an.">

Whisp nummeriert die Stimmen für jede Tonquelle getrennt. Klicke im Live-Transkript auf eine Nummer, um einen Namen zu vergeben.

## 5. Das Meeting vorbereiten

Lass mit Zustimmung aller Beteiligten **Systemaudio** eingeschaltet und klicke auf **Starten**. Füge über **Notizen anhängen** die Datei [pilot.md](pilot.md) hinzu. Wähle **Aktivieren** und dann **Für dieses Meeting aktivieren**.

<img src="../media/de/05-brief.png" width="624" alt="Meeting mit angehängter Datei pilot.md und der Abfrage zur Freigabe automatischer Vorschläge.">

Der Assistent erhält für jeden Vorschlag die gesamte Datei. Verwende eine Markdown-Datei in UTF-8 mit höchstens 32 KB.

## 6. Im Gespräch die Worte finden

Lies im Live-Transkript mit, wie das Team den Start des Kundenportals plant. Whisp schlägt eine englische Formulierung vor und erklärt die Idee auf Türkisch. Mit **Neuer Vorschlag** erhältst du eine weitere Anregung.

<img src="../media/de/06-live.png" width="624" alt="Live-Transkript zum Kundenportal mit einem englischen Formulierungsvorschlag und türkischer Erklärung.">

Du entscheidest, was du sagst. Whisp spricht nicht für dich und schreibt nichts in den Meeting-Chat.

## 7. Die Beschlüsse festhalten

Klicke auf **Beenden** und dann auf **Überblick**. Die türkische Zusammenfassung hält fest, dass am Freitag 20 Kunden eine Einladung erhalten. Am Montag wertest du die Supportanfragen aus und teilst die Ergebnisse mit dem Team.

<img src="../media/de/07-summary.png" width="624" alt="Türkische Zusammenfassung des Pilotstarts mit 20 Kunden und der geplanten Auswertung am Montag.">

Die Zusammenfassung bleibt im Chat. Frag dort nach, wer die Auswertung übernimmt und welche Punkte noch offen sind.

## 8. Eine Aussage wiederfinden

Öffne über die Uhr **Meetings**. Wähle **Pilot fürs Kundenportal** und suche im Transkript nach „Friday“. Mit **Zum Chat hinzufügen** zitierst du eine Zeile. Mit **Exportieren** speicherst du das gesamte Transkript als .txt-Datei.

<img src="../media/de/08-archive.png" width="900" alt="Zwei Treffer für Friday im Transkript, rechts die Optionen zum Zitieren und Exportieren.">

Erst wenn du deine Frage abschickst, erhält der Assistent das Zitat. Du könntest fragen, ob der Termin schon feststand.

## Gut zu wissen

### Wo deine Gespräche gespeichert sind

Whisp speichert die Transkripte der letzten 50 Meetings mit Zeitstempeln lokal in der unverschlüsselten SQLite-Datei whisp-local.sqlite3. Dort liegen auch die Einstellungen und die getrennt geführten Chats. Whisp speichert keine Tonaufnahmen im Archiv.

### Automatische Notizen auf Englisch

Unter **Einstellungen → Modelle** kannst du **Meeting-Notizen automatisch erstellen** einschalten. Bei mindestens vier Gesprächsabschnitten erstellt der gewählte Assistent nach dem Meeting englische Notizen mit Entscheidungen, Aufgaben und nächsten Schritten. Die Funktion ist anfangs aus.

### Ein älteres Meeting zusammenfassen

**Überblick** bezieht sich auf das laufende oder gerade beendete Meeting. Öffne für ein früheres Gespräch das Archiv, wähle **Exportieren** und kopiere den Text aus der .txt-Datei in den Chat. Bitte dort um eine Zusammenfassung. Lange Transkripte kannst du aufteilen.

### Welche Inhalte der Assistent erhält

Mit Whisper und einem lokalen Ollama-Modell kannst du nach der Einrichtung offline arbeiten. Online-Anbieter können je nach Funktion Textauszüge, angehängte Notizen oder Bildschirmfotos erhalten. Für Zusammenfassungen und automatische Notizen kann das gesamte Transkript übermittelt werden. Hol vor dem Mitschreiben und Teilen die Zustimmung der Beteiligten ein.

### Berechtigungen auf dem Mac

Verschiebe Whisp in den Ordner „Programme“ und starte es von dort. Erlaube den Mikrofonzugriff und die Bildschirmaufnahme. Wenn du zu Whisp zurückkehrst, prüft die App den Zugriff erneut. Mit **Im Finder zeigen** kannst du feststellen, ob du der laufenden Kopie die Berechtigungen erteilt hast.

### Whisp schließen

Klicke vor dem Schließen auf **Beenden**, damit Whisp auch die letzten Worte verarbeitet. Über **×** oben rechts oder **Whisp beenden** im Menü schließt du die App. Bei **Ausblenden** läuft die Transkription weiter.

---

[← Zurück zur Übersicht](../README.de.md) · [PDF herunterladen](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-de.pdf)
