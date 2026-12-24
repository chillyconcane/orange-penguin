# Prüfbericht 2026-12-24 – Von Flucht und Eroberung

**Fassung:** Buch-Branch `buch/der-gallische-krieg-modern-erzaehlt` (Stand 9cfa848) plus die Korrekturen aus diesem Bericht.
**Umfang:** alle 9 Kapitel, 28 Abschnitte, vollständig gelesen.
**Prüfarten:** Strukturprüfung (Programm), Sprachmuster-Analyse (Programm, ohne KI), Strukturlektorat, Sprachlektorat, Schlusskorrektur (Text), Fakten- und Kontinuitätsabgleich (nach Kenntnis des Assistenten).
**Grenzen:** Die Fakten wurden nicht gegen eine Ausgabe von Caesar, Hirtius, Plutarch oder Cicero geprüft (keine Quelle im Repository, keine Webrecherche). Rechtschreibung und Grammatik: kein LanguageTool-Server, daher von Hand gelesen. Seitenumbruch und Satz sind nicht geprüft. Ein Faktencheck gegen eine konkrete Ausgabe bleibt offen (`sources/TEXTGRUNDLAGE-UND-RECHTE.md`).

## Gesamteinschätzung

**Bestanden mit Hinweisen.** Die Stimme steht durchgehend: dritte Person, trocken, österreichisch, ohne Pathos, Kapitel enden mit Bild oder Dialog. Rechtschreibung, Zeichensetzung und Anführungszeichen sind sauber und einheitlich („…“). Keine Ich-Form, keine Verbotswörter aus `style.avoid`, keine ankündigenden oder zusammenfassenden Schlusssätze, keine sexuellen Inhalte. Der Sekretär-Faden und die Schulden tragen sich durch das Buch (1.1, 4.1, 9.3).

Die geschichtlichen Angaben stimmen überwiegend mit Caesars Bericht überein (Zahlen, Namen, Abläufe). Es gab einige Ungenauigkeiten und innere Widersprüche; das Eindeutige ist behoben, der Rest steht unten als Rückfrage.

## Durchgeführt und behoben (12 Abschnitte, ohne Handlung oder Stimme zu ändern)

| Abschnitt | Befund | Korrektur |
|---|---|---|
| 1.2 | „im Herbst standen sechs Legionen bereit“: Der Arar-Übergang war im Frühsommer. | „im Frühsommer“ |
| 2.1 | „weitere hunderttausend Landsleute“: Caesar nennt rund 120 000 Germanen insgesamt. | „an die hundertzwanzigtausend Landsleute“ |
| 2.1 | „Das Römische Reich“: 58 v. Chr. war Rom noch eine Republik (Anachronismus). | „Rom“ |
| 3.2 | „Die Remer dagegen zahlten sich aus“: falsches Subjekt bei „sich auszahlen“. | „Für die Remer dagegen zahlte sich ihre Entscheidung aus.“ |
| 3.2 | Die Nervier „wollten sich der ganzen Sache nicht anschließen“: Sie waren Teil des Bundes. | „der sich nicht unterwerfen wollte“ |
| 3.2 | „anders als die Belger“ widerspricht 3.1 (dort kommt bei allen Belgern kein Weinhändler hin). | „noch strenger als die übrigen Belger“ |
| 3.3 | Vier Sätze in Folge mit „Er“ (Hinweis der Sprachanalyse). | zwei Sätze verbunden |
| 3.4 | Die Aduatuker „hätten sich herausgehalten“: Sie waren den Nerviern zu Hilfe unterwegs und kamen zu spät. | „der zu spät gekommen war“, mit einem Halbsatz zum Hilfszug |
| 4.2 | „Im Winter darauf“: Octodurus (4.1) und die Veneter-Vorgeschichte spielen im selben Winter. | „Im selben Winter“ |
| 4.2 | „Ende August“ für die Seeschlacht: Caesar nennt kein Datum. | „im Spätsommer“ |
| 4.3 | „kam einem Matrosen die Idee“: Caesar nennt keinen Erfinder. | „kam jemand auf die Idee“ |
| 5.2 | „drei Gründen, die er selbst aufzählt“, doch der dritte wird ausdrücklich nicht genannt. | „von denen er zwei selbst aufzählt“ |
| 6.2 | Der Satz über Britannien („weder Gold noch Silber … Sklaven und ein paar Perlen“) steht nicht bei Caesar. Es ist ein Gedanke Ciceros in einem Brief an Atticus; die Perlen stammen von Sueton. | Cicero als Urheber, ohne Perlen |
| 8.2 | „Häduer … auf Seiten der Aufständischen waren“, später „wechselten die Seite“: doppelt. | „ins Wanken geraten waren“ |
| 8.2 | „erste Niederlage, die Caesar im Feld hinnehmen musste“ widerspricht 6.3 („erste große Niederlage“, Sabinus und Cotta). | „persönlich“ |
| 8.2 | Rede: „nicht am Gelände“, Schlusssatz: „Schuld dem Gelände und den Soldaten“. | „die Schuld den Soldaten“ |
| 9.1 | „in keinem sagt er ‚ich‘“: Caesar schreibt gelegentlich „wir“ und selten „ich“. | „kaum einmal“ |
| 9.3 | „was im Winter darauf kommen würde“: Der Rubikon-Übergang war im Januar 49, also im Jahr darauf. | „im Jahr darauf“ |

Inhalt, Handlung und Pointen blieben unverändert. Alle Änderungen sind Wortlaut im Rahmen der Stimme.

## Rückfragen an Peter (offen, nicht geändert)

Die Befunde stehen mit Nummer in `editorial/pruefbericht-2026-12-24.yml`.

**Wesentlich**

- **b-001, Kapitel 7:** Der Titel verspricht „die Rache“, aber kein Abschnitt erzählt sie (Caesars Rache an den Eburonen 53 v. Chr., Ambiorix entkommt). Sie kommt nur nebenbei in 9.1 vor. Soll ein Abschnitt dazukommen, oder soll der Titel „die Rache“ streichen?
- **b-002, 9.2:** Der Sekretär und Caesar prüfen dort einen Satz von Hirtius. Nach 9.1 schrieb Hirtius das achte Buch aber nach Caesars Tod. Soll der Sekretär dort Hirtius sein, soll die Szene anders gerahmt werden, oder ist das bewusst ein Zeitsprung?
- **b-003, buchweit:** Viele Absätze enden auf eine kleine Lebensweisheit mit „Das ist …“ (z. B. 1.1 „Das ist das Schöne an Plänen …“, 3.2 „Das ist eine Eigenheit jeder neuen Technik …“, 4.1 „Das ist ein Hinweis …“, 4.2, 6.3, 8.1). Einzeln wirken sie als Pointe, gehäuft gelten sie nach `docs/QUALITAETSSICHERUNG.md` als „erklärende Moral am Absatzende“. Soll ich sie ausdünnen (etwa die Hälfte streichen)?

**Mittel**

- **b-004, 1.1:** „fünfundzwanzig Millionen Sesterzen“ Schulden. Die Überlieferung nennt unterschiedliche Summen (Plutarch: 1300 Talente, rund 31 Millionen Sesterzen). Welche Quelle gilt für das Buch?
- **b-005, Titel 6.1:** „Fünfhundert Schiffe“ passt weder zum Text (600 Transporter und 28 Kriegsschiffe) noch zu Caesars Gesamtzahl von rund 800 beim Auslaufen. Titel anpassen?
- **b-006, 5.1:** „Caesar erfuhr davon in einem Brief seiner Freunde“ ist nirgends belegt. Plutarch erzählt, Caesar habe dem Senat einen Schmähbrief auf Cato geschickt. Soll die Stelle auf Plutarch umgestellt oder gestrichen werden?
- **b-007, buchweit:** Der Sekretär-Gag beschließt etwa 15 der 28 Abschnitte, die Formel „ohne Kommentar / ohne Pointe“ kehrt sechsmal wieder (3.3, 3.4, 6.1, 7.3, 9.1 u. a.). Als Running Gag gewollt (`style.features`), aber auf Dauer vorhersehbar. Variieren?

**Gering**

- **b-008, 3.2/3.3:** „der Fluss Sabis, der heute Selle heißt“: In der Forschung ist Selle oder Sambre umstritten. Eine Seite festlegen oder „vermutlich“ ergänzen?
- **b-009, 4.3:** Der Trick des Sabinus bei den Unelliern: Bei Caesar schickt er einen Sklaven als scheinbaren Überläufer. Der Text sagt, er „ließ sich beobachten“. Genauer fassen?
- **b-010, 5.2:** Caesars zweiter genannter Grund für den Rheinübergang, die Strafe an den Sugambrern, fehlt; stattdessen stehen die Ubier an zweiter Stelle. Ergänzen?
- **b-011, 6.3:** Der Rest der Legion „fiel unter den Schwertern“; bei Caesar kehrt er ins Lager zurück und tötet sich dort in der Nacht. Dieselbe Wendung steht schon bei Dumnorix (6.1).
- **b-012, 8.3:** Die Übergabe des Vercingetorix mischt Caesars Stuhl mit Plutarchs Ritt im Kreis. Als Mischung stehenlassen oder die Quelle klarstellen?
- **b-013, 9.1:** Der letzte Satz „Aus diesen Geschichten besteht das achte Buch …“ fasst zusammen; ein Schluss auf dem Bild („sehr viele Lager“) wäre schärfer.
- **b-014, 9.3:** „Widersprochen hat Caesar nicht“ nach Plutarchs Zahlen: Plutarch schrieb rund 150 Jahre nach Caesars Tod. Die Pointe trägt, ist aber sachlich schief.
- **b-015, buchweit:** Faktencheck gegen eine konkrete Ausgabe steht weiter aus. Auch die Zahlen im Text („nach Caesars Zahlen“) sind nur nach Kenntnis des Assistenten geprüft.

## Sprachmuster-Analyse (Programm)

37 Hinweise (`analysis/language/run-001.md`): 34 Wortwiederholungen (meist Eigennamen „Caesar“, „Belger“ in kurzen Absätzen, bei Erzählung in dritter Person kaum vermeidbar), 2 gleiche Satzanfänge (3.3 behoben; 8.2 ist die bewusste „Er sagte …“-Reihe der Rede und bleibt) und 1 langer Satz (8.2, 43 Wörter; bewusster Ausholsatz nach „Man muss sich das so vorstellen:“, bleibt). Keine KI-Muster nach `templates/qa/ki-muster.yml`. Rechtschreibung und Grammatik hat das Programm ohne Server nicht geprüft; sie wurden von Hand gelesen, es fanden sich keine Fehler.

## Ergebnis

Strukturprüfung: bestanden. Sprache und Schlusskorrektur: bestanden mit Hinweisen. Fakten und Kontinuität: bestanden mit Hinweisen, 3 wesentliche und 12 weitere offene Punkte. Das ist eine Empfehlung, keine Freigabe; alle Abschnitte bleiben `ready_for_approval`, `approvals.yml` ist unverändert.
