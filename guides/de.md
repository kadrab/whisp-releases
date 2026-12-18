# Whisp in Bildern

[English](en.md) · [Türkçe](tr.md) · [Español](es.md) · **Deutsch** · [Français](fr.md)

[← Zurück zur Übersicht](../README.de.md) · **[PDF herunterladen](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-de.pdf)** · Whisp 0.3.0

Begleite ein Team beim Pilotstart seines Kundenportals. In zehn Schritten lernst du Whisp von der Einrichtung bis zur Suche im Archiv kennen.

> Das Meeting, die KI-Antworten und die Geräteangaben sind Beispiele. Hier wird ein englisches Gespräch ins Deutsche übersetzt. Für die KI-Antworten gilt die Einstellung **Automatisch**.

Hol vor dem Mitschreiben die Zustimmung aller Beteiligten ein. Lass **Systemaudio** für die Gegenseite eingeschaltet. Auch andere Apps können darüber zu hören sein.

## 1. Die Sprache der App wählen

Whisp startet zunächst auf Türkisch. Wähle auf der ersten Karte **Deutsch** und klicke auf **Weiter**. Die Tour führt dich in neun Schritten durch die App, ohne eine Aufnahme zu starten.

<img src="../media/de/01-tour.png" width="624" alt="Erste Karte der Tour mit Sprachauswahl und einem Hinweis auf die Einstellungen.">

Mit **Überspringen** oder **Esc** verlässt du die Tour. Klicke oben links auf das **W**, um sie erneut zu starten.

## 2. Ein Whisper-Modell laden

Öffne **Einstellungen → Modelle → Whisper-Modelle → Ansehen**. Wähle bei **Small** die Variante **Mehrsprachig** und klicke auf **Laden und nutzen**. Whisp prüft die Datei und aktiviert das Modell.

<img src="../media/de/02-whisper.png" width="616" alt="Whisper empfiehlt für das Beispielgerät Small. Die mehrsprachige Variante ist ausgewählt.">

Das mehrsprachige Modell erkennt die gesprochene Sprache automatisch. Modelle mit .en im Namen verstehen nur Englisch.

## 3. Den Assistenten auswählen

Voreingestellt ist **Codex CLI**. Installiere für dieses Beispiel Ollama und lade ein lokales Chatmodell herunter. Wähle unter **Einstellungen → Modelle** erst **Ollama**, dann dein Modell und klicke auf **Modell wählen**.

<img src="../media/de/03-assistant.png" width="480" alt="Die Modelleinstellungen zeigen Ollama als aktiven Assistenten und zwei lokal verfügbare Modelle.">

Alternativ kannst du **Claude Code** per CLI oder eine **API** nutzen. Der Assistent übernimmt Übersetzungen, Vorschläge und Zusammenfassungen.

## 4. Zwei Sprachen getrennt einstellen

Öffne **Einstellungen → Audio → Sprachen**. Wähle **Deutsch** als **Zielsprache** und lass die **KI-Antwortsprache** auf **Automatisch**. Speichere mit **Fertig**.

<img src="../media/de/04-languages.png" width="480" alt="Deutsch als Zielsprache der Live-Übersetzung und Automatisch als KI-Antwortsprache.">

Für Übersetzung und KI-Antworten stehen jeweils 100 Sprachen zur Wahl. Bei **Automatisch** verwendet jede Funktion ihre eigene Standardsprache.

## 5. Stimmen im Transkript zuordnen

Aktiviere unter **Einstellungen → Audio → Transkript** die Option **Sprecherzuordnung · pyannote**. Wähle hier nur **Systemaudio** aus. Das Kästchen **Mikrofon** bleibt leer.

<img src="../media/de/04-audio.png" width="480" alt="Die Sprecherzuordnung ist nur für das Systemaudio eingeschaltet. Das Mikrofon ist nicht ausgewählt.">

Deine Beiträge erscheinen als **Du**. Klicke im Live-Transkript auf die Nummer einer anderen Person, um ihr einen Namen zu geben.

## 6. Notizen für Vorschläge nutzen

Klicke mit Zustimmung aller Beteiligten auf **Starten**. Füge über **Notizen anhängen** die Datei [pilot.md](pilot.md) hinzu. Wähle **Aktivieren** und bestätige mit **Für dieses Meeting aktivieren**.

<img src="../media/de/05-brief.png" width="624" alt="Die Datei pilot.md ist angehängt. Whisp fragt, ob Ollama Vorschläge für dieses Meeting erstellen darf.">

Der Assistent erhält für jeden Vorschlag die gesamte Datei und den letzten Gesprächsverlauf. Verwende eine Markdown-Datei in UTF-8 mit höchstens 32 KB.

## 7. Live-Übersetzung einschalten

Klicke im Live-Transkript auf **Übersetzen**. Prüfe Zielsprache und Assistent und wähle **Für dieses Meeting aktivieren**. Die Freigabe für die Übersetzung ist unabhängig von der für Vorschläge.

<img src="../media/de/05-consent.png" width="624" alt="Whisp fragt nach der Freigabe für die Live-Übersetzung ins Deutsche mit Ollama.">

Whisp übersetzt nur neue, endgültige Zeilen. Die Übersetzungen bleiben im Arbeitsspeicher und verschwinden, wenn du die Funktion oder das Meeting beendest.

## 8. Mitlesen und das Wort ergreifen

Unter den englischen Zeilen liest du die deutsche Übersetzung. Whisp schlägt auf Englisch vor, am Montag gemeinsam die Supporttickets zu prüfen, und erklärt die Idee auf Türkisch.

<img src="../media/de/06-live.png" width="624" alt="Englisches Gespräch mit deutscher Übersetzung und einem zweisprachigen Vorschlag zu den Supporttickets.">

Mit **Neuer Vorschlag** erhältst du eine weitere Idee. Wählst du eine bestimmte **KI-Antwortsprache**, erscheinen beide Zeilen des Vorschlags in dieser Sprache.

## 9. Die Beschlüsse festhalten

Klicke auf **Beenden** und dann auf **Überblick**. Bei **Automatisch** ist die Zusammenfassung auf Türkisch. Am Freitag erhalten 20 Kunden eine Einladung, am Montag prüfst du die Supporttickets und teilst die Ergebnisse.

<img src="../media/de/07-summary.png" width="624" alt="Die türkische Zusammenfassung nennt die Einladungen am Freitag und deine Aufgabe für Montag.">

Die Zusammenfassung bleibt im Chat. Frag dort nach, welche Punkte noch offen sind.

## 10. Eine Aussage wiederfinden

Öffne über das Uhrsymbol **Meetings** und wähle **Pilot fürs Kundenportal**. Suche rechts im Transkript nach „Friday“. Mit **Zum Chat hinzufügen** zitierst du eine Zeile, mit **Exportieren** speicherst du eine .txt-Datei.

<img src="../media/de/08-archive.png" width="900" alt="Im ausgewählten Meeting sind beide Treffer für „Friday“ markiert. Rechts stehen die Optionen zum Zitieren und Exportieren.">

„Friday“ kommt zweimal vor. Vergleiche den Vorschlag mit der Zusage. Dein Zitat erhält der Assistent erst, wenn du die Frage abschickst.

## Weitere Audioeinstellungen

### Die Leistung anpassen

Öffne **Einstellungen → Audio → Leistung**. Mit **Automatisch** reduziert Whisp bei Verzögerungen zuerst die Vorschau und bei Bedarf auch die Sprecheranalyse. Sobald die Last sinkt, passt Whisp beides wieder an.

<img src="../media/de/performance.png" width="480" alt="Die Registerkarte Leistung mit automatischem Profil und Optionen für die Textvorschau.">

### Präsentationsfolien verfolgen

Unter **Einstellungen → Audio → Folien** kannst du **Folien verfolgen** aktivieren. Bei Änderungen erhält der Assistent ein Bildschirmfoto und den letzten Gesprächsverlauf. Hol dafür vorab die Zustimmung aller ein.

<img src="../media/de/slides.png" width="480" alt="Die Registerkarte Folien mit der Option zur Folienverfolgung und dem Prüfintervall.">

## Gut zu wissen

### Gesprächsverlauf auf deinem Gerät

Whisp speichert die Originaltranskripte der letzten 50 Meetings mit Zeitstempeln in der unverschlüsselten SQLite-Datei whisp-local.sqlite3. Sie enthält auch Einstellungen und den separaten Chatverlauf. Tonaufnahmen und Live-Übersetzungen landen nicht im Archiv.

### Automatische Meeting-Notizen

Aktiviere unter **Einstellungen → Modelle** die Option **Meeting-Notizen automatisch erstellen**. Ab vier Gesprächsabschnitten bittet Whisp den Assistenten am Ende um Notizen zu Beschlüssen, Aufgaben und nächsten Schritten. Bei **Automatisch** sind diese Notizen auf Englisch. Die Funktion ist anfangs aus.

### Ein früheres Meeting zusammenfassen

**Überblick** bezieht sich auf das laufende oder gerade beendete Meeting. Öffne für ein früheres Gespräch **Meetings**, wähle **Exportieren** und kopiere den gewünschten Text aus der .txt-Datei in den Chat. Bitte um eine Zusammenfassung. Lange Transkripte kannst du aufteilen.

### Was der Assistent erhält

Mit Whisper und einem lokalen Ollama-Modell kannst du nach der Einrichtung offline arbeiten. Online-Anbieter erhalten je nach Funktion neue Textzeilen, Notizen oder Bildschirmfotos. Für Zusammenfassungen und automatische Notizen kann das gesamte Transkript übertragen werden. Hol vor dem Mitschreiben und Teilen die Zustimmung aller Beteiligten ein.

### Berechtigungen auf dem Mac

Verschiebe Whisp in den Ordner „Programme“ und starte es von dort. Erlaube den Mikrofonzugriff und die Bildschirmaufnahme. Sobald du zu Whisp zurückkehrst, prüft die App die Berechtigungen erneut. Mit **Im Finder zeigen** siehst du, welche Kopie gerade läuft.

### Whisp schließen

Klicke zuerst auf **Beenden**, damit Whisp auch die letzten Worte verarbeitet. Über **×** oben rechts oder **Whisp beenden** im Menü **…** schließt du die App. Bei **Ausblenden** läuft die Transkription weiter.

---

[← Zurück zur Übersicht](../README.de.md) · [PDF herunterladen](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-de.pdf)
