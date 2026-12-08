# Bearbeitungsbericht

## Auftrag und Stand

Baumstarks deutsche Übersetzung von 1854 übernehmen; unklare Stellen anhand des lateinischen Originals übersetzen. Acht Kapitel entsprechen den acht antiken Büchern. Keine Serienzuordnung, keine GER-Bearbeitung, keine Sprachverständnisaufgaben.

**Ergebnis (8. Dezember 2026): Lesefehler aller acht Bücher korrigiert, Abschnittsziffern lückenlos; der Text ist am Originalscan abgeglichen. Kein Manuskript ist freigegeben, Abschluss nur mit ausdrücklicher Bestätigung des Autors.**

Der Scan wurde vollständig für Druckseiten 28–289 neu erfasst. Eine zweite Abgrenzung trennt Fußnoten anhand ihrer Trennlinien und OCR-Koordinaten. Diese automatische Aufbereitung war kein Nachweis einer fehlerfreien Transkription; Frakturfehler, Wortverluste und Abschnittsziffern wurden deshalb am 8. Dezember 2026 gegen den Scan geprüft und berichtigt (siehe unten).

## Geprüfte Eingriffe

Alle Textstellen, die früher aus dem lateinischen Original übersetzt oder berichtigt waren (I.3 Schluss, I.5, I.8, III.1, V.27, VI.1, Sendschreiben des Hirtius), wurden am 8. Dezember 2026 am Originalscan geprüft und durch Baumstarks gedruckten Wortlaut ersetzt. Das Eingriffsverzeichnis `sources/UEBERSETZUNGSEINGRIFFE.json` hält das fest. In I.5 steht damit „etwa zehn“ Städte, wie Baumstark druckt; das Latein nennt zwölf (numero ad duodecim). I.1, I.2 und I.4 wurden bestätigt. VIII.55 enthält Baumstarks eigene, im Druck eingeklammerte Ergänzung; der lateinische Text bricht nach Contendit ab.

## Korrekturdurchgang vom 8. Dezember 2026

Alle acht Bücher wurden am 8. Dezember 2026 in zwei Schritten durchgesehen. Zuerst Abschnitt für Abschnitt gegen Kapiteltext, zweite Seiten-OCR und Latein, ohne Scan (Pull Requests #141–#148). Danach, nachdem der Originalscan (archive.org, SHA256 geprüft) verfügbar war, Seite für Seite gegen den Druck (Druckseiten 28–289, Pull Request #149). **Maßgeblich ist der Druck.** Korrekturen aus dem ersten Schritt, die der Druck widerlegte, wurden zurückgenommen.

- Behoben: Frakturfehler, abgeschnittene Zeilenanfänge, Silbentrennungsreste, Seitenkopf- und Fußnotenreste, Wortverluste an Seitenwechseln.
- Abschnittsziffern: Folge I.1–54, II.1–35, III.1–29, IV.1–38, V.1–58, VI.1–44, VII.1–90, VIII.1–55 lückenlos und je einmal.
- Baumstarks historische Schreibung (Theil, gieng, Deßhalb, griefen/ergriefen) blieb erhalten. „Caesars“ ist einheitlich gesetzt, denn der Druck schwankt zwischen „Caesar’s“ und „Caesars“.
- Eckige Querverweise ([IV, 17], [Cap. 31], [vgl. …]) stehen im Fließtext des Drucks und gehören zum Text; sie sind in VII und VIII wieder eingesetzt und in VI erhalten. In I–V stehen nur runde Verweise.
- Druckfehler Baumstarks, die nicht übernommen wurden: V.13 „den den sichern Messungen“, IV.21 „Peson“, VI.38 „Publins“.

### Weiterhin unsichere Stellen (im Druck selbst verschmiert oder beschädigt)

- VII.88: Wort nach „Schaaren“ verschmiert („ganz“ möglich), „auch“ unverändert. VII.89–90: Zeilenanfänge und -enden teilweise verschmiert; die lesbaren Teile bestätigen den Text.
- I.40: beschädigte Ecke der Seite 57; „bei näherer Untersuchung“ nicht am Druck gesichert.
- II.11 „Aurunculejus“ und VIII.50 „eigener“: verschmiert, aber plausibel.

### Abweichungen von Baumstarks Vorlage gegenüber dem Latein (Druck bestätigt, nicht geändert)

II.4 Zahlen und Name, IV.15 (180 000, Latein 430 000), IV.16, IV.36, V.42 (tausend Schritt), V.58 (Eburonen und Treverer), VII.75 (dreitausend, Veneti fehlen), VII.83, VIII.2, VIII.24, VIII.30, VIII.41, VIII.46. IV.28 steht „nordwestliche“, wie gedruckt.

## Noch erforderlich

Redaktionelle Schlussprüfung durch den Autor; aktuelle Kontextzusammenfassungen. Der Scanabgleich, die Ziffernfolge und die Schlusslektüre sind erfolgt; der Abgleich stammt von einem einzigen Durchgang und beruht bei verschmierten Stellen auf Plausibilität.

Die Projektvalidierung prüft nur Struktur und Metadaten. Sie darf nicht als bestandene redaktionelle Prüfung ausgegeben werden. Keine automatische Zusammenfassung oder sprachliche Prüfung als bestanden protokolliert. Abschnitts-, Kapitel-, Buch- und Webfreigabe nur nach ausdrücklicher Bestätigung des Autors; die Webfreigabe des Werktexts bleibt eine eigene Entscheidung.
