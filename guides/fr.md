# Whisp en images

[English](en.md) · [Türkçe](tr.md) · [Español](es.md) · [Deutsch](de.md) · **Français**

[← Retour à la présentation](../README.fr.md) · **[Télécharger le PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-fr.pdf)** · Whisp 0.3.0

Suivez en dix étapes une réunion sur le lancement d’un portail client, du choix du modèle à la recherche d’une décision.

> La réunion, les réponses de l’IA et les caractéristiques de l’appareil sont fictives. Dans cet exemple, Whisp traduit une discussion en anglais vers le français. La langue des réponses reste sur **Automatique**.

Demandez l’accord des participants avant de transcrire. Activez **Son du système** pour inclure les autres participants. Vous pourriez aussi capter le son d’autres applications.

## 1. Choisir la langue de l’application

Au premier lancement, Whisp s’ouvre en turc. Sélectionnez **Français** sur la première carte, puis cliquez sur **Suivant**. La visite présente les commandes en neuf étapes sans lancer d’enregistrement.

<img src="../media/fr/01-tour.png" width="624" alt="Première carte de la visite avec le sélecteur de langue et une indication pour ouvrir les paramètres.">

Cliquez sur **Passer** ou appuyez sur **Échap** pour quitter la visite. Pour la relancer, cliquez sur le **W** en haut à gauche.

## 2. Télécharger un modèle Whisper

Ouvrez **Paramètres → Modèles → Modèles Whisper → Parcourir**. Choisissez **Small**, puis la variante **Multilingue**. Cliquez sur **Télécharger et utiliser** pour que Whisp vérifie et active le modèle.

<img src="../media/fr/02-whisper.png" width="616" alt="La bibliothèque Whisper recommande le modèle Small pour cet appareil. La variante multilingue est sélectionnée.">

Le modèle multilingue détecte automatiquement la langue parlée. Les modèles dont le nom contient .en reconnaissent uniquement l’anglais.

## 3. Choisir son assistant

Whisp utilise **Codex CLI** par défaut. Pour cet exemple, installez Ollama et téléchargez un modèle de dialogue local. Dans **Paramètres → Modèles**, sélectionnez **Ollama**, puis votre modèle et cliquez sur **Choisir le modèle**.

<img src="../media/fr/03-assistant.png" width="480" alt="Ollama est sélectionné dans les paramètres des modèles. Deux modèles locaux sont disponibles.">

Vous pouvez aussi utiliser **Claude Code** en ligne de commande ou une **API**. L’assistant traduit les échanges et prépare les suggestions et les résumés.

## 4. Choisir les langues de travail

Ouvrez **Paramètres → Audio → Langues**. Choisissez **Français** comme **Langue de traduction** et laissez **Langue de l’IA** sur **Automatique**. Cliquez sur **Terminé**.

<img src="../media/fr/04-languages.png" width="480" alt="Le français est sélectionné pour la traduction et la langue de l’IA reste en mode automatique.">

Chaque liste propose 100 langues. Vos deux choix sont indépendants. En mode **Automatique**, chaque fonction conserve sa langue par défaut.

## 5. Distinguer les voix de la réunion

Dans **Paramètres → Audio → Transcription**, activez **Identification des voix · pyannote**. Cochez uniquement **Son du système** et laissez **Micro** décoché.

<img src="../media/fr/04-audio.png" width="480" alt="L’identification des voix est active pour le son du système uniquement. La case du micro est décochée.">

Vos interventions portent la mention **Vous**. Cliquez sur le numéro d’un autre intervenant dans la transcription pour lui donner un nom.

## 6. Joindre des notes à la réunion

Avec l’accord de tous, cliquez sur **Démarrer**. Sélectionnez **Joindre des notes** et choisissez [pilot.md](pilot.md). Cliquez sur **Activer**, puis sur **Activer pour cette réunion**.

<img src="../media/fr/05-brief.png" width="624" alt="Whisp demande votre accord pour utiliser pilot.md et les derniers échanges afin de proposer des idées avec Ollama.">

À chaque suggestion, l’assistant reçoit le fichier entier et les derniers échanges. Choisissez un fichier Markdown en UTF-8 de 32 Ko maximum.

## 7. Activer la traduction en direct

Dans la transcription en direct, cliquez sur **Traduire**. Vérifiez la langue et l’assistant, puis cliquez sur **Activer pour cette réunion**. Cette autorisation est indépendante de celle des suggestions.

<img src="../media/fr/05-consent.png" width="624" alt="Demande de confirmation pour traduire les nouvelles lignes en français avec Ollama.">

Whisp traduit les nouvelles lignes dès qu’elles sont définitives. Les traductions disparaissent quand vous désactivez la fonction ou terminez la réunion.

## 8. Suivre la discussion et intervenir

La traduction française apparaît sous chaque réplique en anglais. Whisp vous suggère en anglais de revoir les demandes d’assistance ensemble lundi et explique cette idée en turc.

<img src="../media/fr/06-live.png" width="624" alt="Échanges en anglais traduits en français et suggestion bilingue sur les demandes d’assistance à examiner lundi.">

Cliquez sur **Nouvelle suggestion** pour une autre idée. Si vous fixez la **Langue de l’IA**, les deux lignes de la suggestion seront dans cette langue.

## 9. Retrouver les décisions

Cliquez sur **Terminer**, puis sur **Résumé**. En mode **Automatique**, le résumé est en turc. Vendredi, 20 clients recevront une invitation et lundi, vous examinerez les demandes d’assistance et partagerez vos conclusions.

<img src="../media/fr/07-summary.png" width="624" alt="Le résumé en turc indique les invitations prévues vendredi et votre tâche pour lundi.">

Le résumé reste dans le chat. Demandez par exemple à qui communiquer vos conclusions ou quels points restent en suspens.

## 10. Retrouver une phrase précise

Dans **Réunions**, ouvrez **Pilote du portail client**. Cherchez « Friday » dans la transcription à droite. Cliquez sur **Ajouter au chat** pour citer une phrase ou **Exporter** pour obtenir un fichier .txt.

<img src="../media/fr/08-archive.png" width="900" alt="Les deux occurrences de « Friday » sont surlignées dans la réunion sélectionnée. Les commandes de citation et d’export sont visibles.">

« Friday » apparaît deux fois. Comparez la proposition et la décision. L’assistant reçoit la citation quand vous envoyez votre question.

## Autres paramètres audio

### Ajuster les performances

Dans **Paramètres → Audio → Performances**, choisissez **Automatique**. Si la transcription prend du retard, Whisp réduit la fréquence des aperçus, puis celle de l’analyse des voix si nécessaire.

<img src="../media/fr/performance.png" width="480" alt="Onglet Performances avec le mode automatique et les réglages de l’aperçu.">

### Suivre une présentation

Sous **Paramètres → Audio → Diapos**, activez **Suivre les diapositives** avec l’accord de tous. À chaque changement, l’assistant reçoit une capture d’écran et le texte des derniers échanges.

<img src="../media/fr/slides.png" width="480" alt="Onglet Diapos avec la commande de suivi et l’intervalle de vérification.">

## Pour aller plus loin

### Où sont conservées vos réunions ?

Whisp conserve les transcriptions originales horodatées des 50 dernières réunions sur votre ordinateur. Le fichier SQLite non chiffré whisp-local.sqlite3 contient aussi les réglages et un historique distinct des chats. Les archives ne contiennent ni enregistrements audio ni traductions en direct.

### Notes de réunion automatiques

Dans **Paramètres → Modèles**, activez **Créer automatiquement des notes de réunion**. Si la transcription compte au moins quatre segments, l’assistant relève les décisions et les tâches en fin de réunion. En mode **Automatique**, ces notes sont en anglais. Cette fonction est désactivée par défaut.

### Résumer une ancienne réunion

**Résumé** concerne la réunion en cours ou celle qui vient de se terminer. Pour une réunion antérieure, ouvrez-la dans **Réunions**, cliquez sur **Exporter** et copiez le passage du fichier .txt dans le chat. Demandez un résumé. Si le texte est long, envoyez-le en plusieurs parties.

### Ce que reçoit votre assistant

Une fois Whisper et un modèle Ollama local installés, vous pouvez travailler hors ligne. Selon la fonction, un fournisseur en ligne peut recevoir de nouvelles lignes de texte, des notes ou des captures d’écran. Les résumés et notes automatiques peuvent nécessiter l’envoi de toute la transcription. Demandez l’accord des participants avant de transcrire ou de partager leurs propos.

### Autorisations sur Mac

Placez Whisp dans le dossier Applications et lancez-le depuis ce dossier. Autorisez l’accès au micro et l’enregistrement de l’écran. Whisp vérifie de nouveau les autorisations à votre retour. **Afficher dans le Finder** vous permet de vérifier quelle copie de l’application est ouverte.

### Quitter Whisp

Cliquez d’abord sur **Terminer** pour laisser Whisp transcrire les derniers mots. Cliquez sur **×** en haut à droite ou choisissez **Quitter Whisp** dans le menu **…**. Si vous choisissez **Masquer**, la transcription continue.

---

[← Retour à la présentation](../README.fr.md) · [Télécharger le PDF](https://raw.githubusercontent.com/kadrab/whisp-releases/main/guides/whisp-fr.pdf)
