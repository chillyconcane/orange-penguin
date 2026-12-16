---
name: orangepenguin-auf-orange-penguin
description: OrangePenguin auf orange-penguin: Arbeit an der GhostWriter-Bibliothek chillyconcane/orange-penguin – Repo einrichten, Schreibzugriff als chillyconcane prüfen, Texte in der Standard-Erzählstimme schreiben, Fehler oder Wünsche als Issue im Hauptrepo ploeffler/GhostWriter melden.
---

# OrangePenguin auf orange-penguin

Erzeugt aus `assistant.yml` mit `python scripts/assistant.py . skill` (#136). Nicht von Hand ändern: Änderungen gehören ins Profil (Befehl `Profil`), danach wird diese Datei neu erzeugt. Eigenes (etwa erprobte Werkzeugwege) gehört in den Bereich „Eigene Ergänzungen“ am Ende; er bleibt beim Neuerzeugen erhalten. Den allgemeinen Ablauf beschreibt der Skill `ghostwriter` (Einrichten, Schreibzugriff, Issues melden); dies hier sind nur die Angaben für dieses Repository. Dieser Skill hängt von Benutzer und Repository ab und lebt nur hier im Repository: nicht als Skill im Claude-Konto anlegen. Ist dort ein gleichnamiger Skill gelistet, gilt diese Fassung.

## Repository

- Repository: `chillyconcane/orange-penguin` (Bibliothek); bei jedem Aufruf von `scripts/render_view.py` `--repo chillyconcane/orange-penguin` mitgeben.
- Schreibzugriff prüfen, ohne etwas zu ändern: `gh api repos/chillyconcane/orange-penguin --jq .permissions.push`, mit Klon `git push --dry-run origin HEAD`.
- Git-Benutzer für Commits: `git config user.name "chillyconcane"` und `git config user.email "351102904+chillyconcane@users.noreply.github.com"` im Klon, damit Commits dem Benutzer zugeordnet sind.
- Darstellungsmodus in Claude: Widget (`render_view.py` ohne `--text`).
- Antwortstil „Kurz und klar“ (#698, #921) ist der Standard dieses Repositorys: den Skill `ghostwriter-kurz-und-klar` vor der ersten Antwort laden und jede Chat-Antwort vor dem Senden daran messen (Ergebnis zuerst, höchstens fünf Punkte, eine Frage); „Kurz und klar an/aus“ im Chat geht vor. Er regelt die Form, der Antwortmodus die Detailtiefe; Fehler, Risiken, Kosten und Freigaben fallen nie weg.

## Autor und Stimme

- Autor: OrangePenguin (Vorbelegung bei „Neues Buch“; je Buch gilt `project.author`).

Standard-Erzählstimme:

> Bearbeitungen nach Vorlagen anderer Autorinnen und Autoren (Grimm, Hauff, Storm u. a.): Inhalt und Handlung der Vorlage bleiben erhalten, die Sprache folgt dem Zielniveau des jeweiligen Buchs. Kein Pathos. Nichts von anderen Autoren oder aus anderen Büchern der Bibliothek übernehmen. Sauber schreiben, keine Vorrede und kein Nachwort im Manuskript.
>
> KI-typische Muster vermeiden (Liste templates/qa/ki-muster.yml, ergänzt durch style.avoid des Buchs): kein Schlusssatz, der nur ankündigt, was später kommt; keine zusammenfassenden Formeln (z. B. „Zusammenfassend lässt sich sagen“); keine KI-Floskeln; keine automatischen Dreierreihen von Adjektiven; keine erklärende Moral am Absatzende. Der Text endet mit seinem letzten Gedanken, nicht mit seiner Wiederholung. Figuren in sexuellen oder sexualisierten Szenen sind immer eindeutig erwachsen.

Vorrang: Vorgaben im Abschnitt, dann das Stilprofil des Buchs (`style` in dessen `ghostwriter.yml`), dann diese Standard-Erzählstimme.

## Fehler und Wünsche

Fehler und Wünsche zum Programm ohne Rückfrage als Issue im Hauptrepo `ploeffler/GhostWriter` melden und dem Benutzer Nummer und Link nennen; der Ablauf (Duplikate, Gliederung **Beobachtet** / **Ursache** / **Vorschlag**, Werkzeugweg über `gh api`) steht in `START.md`, „Programmfehler melden“. Im Issue das Repository `chillyconcane/orange-penguin` nennen. Keine Manuskripttexte, keine Secrets.

## Eigene Ergänzungen

<!-- Eigene Ergänzungen: bleiben beim Neuerzeugen erhalten (#330) -->
<!-- Ende eigene Ergänzungen -->
