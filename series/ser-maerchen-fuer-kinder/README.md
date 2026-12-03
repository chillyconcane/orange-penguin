# Märchen für Kinder

Eigenständige Märchenbände zum Lesen, Vorlesen und Zuhören. Alter, Lesefertigkeit, Deutschkenntnisse und Hörverstehen getrennt beurteilen. A1/A2/B1 sind redaktionelle Zielniveaus, keine Zertifizierung und keine Altersangaben.

| Band | Buch-Branch | Zielniveau | Status |
|---|---|---|---|
| 1 · Der süße Brei | `buch/der-suesse-brei` | A1 | Bearbeitung in Arbeit, keine Veröffentlichungsfreigabe |
| 2 · Die Bremer Stadtmusikanten | `buch/die-bremer-stadtmusikanten` | A2 | Bearbeitung in Arbeit, keine Veröffentlichungsfreigabe |
| 3 · Frau Holle | `buch/frau-holle` | B1 | Bearbeitung in Arbeit, keine Veröffentlichungsfreigabe |

## Gemeinsame Vorgaben
- [Illustrationsregeln für die gesamte Serie](illustrationen/README.md).
- Sprachlich vereinfachte Bearbeitungen nach Grimm, als solche kennzeichnen; Originalfassung und Bearbeitung getrennt halten.
- Wortschatz, Verständnisfragen mit Lösungen und Vorlese-/Gesprächsimpulse je Band; Erklärungen außerhalb der Erzählung.
- Keine zusätzliche Moral und keine nicht belegten Handlungselemente. Historische Drohungen, Gewalt und Wertungen bei der Bearbeitung sichtbar dokumentieren.
- Neue visuelle Figurenmerkmale sind Entwürfe. Text- und Bildfreigaben bleiben getrennt von Speicherung und technischer Prüfung.
- Quelldokumentation je Werk; zentrale Rechercheentscheidung unter `sources/README.md` beachten. Für die verwendete Ausgabe genaue Fundstelle und Bearbeitungsänderungen nennen.

## Speichern und Übernehmen
Auftrag vom 4. Dezember 2026: zusammenhängende Arbeitsstände regelmäßig sichern, in Pull Requests sammeln und nach erfolgreichem GitHub-Job `validate` des aktuellen PR-Stands automatisch als Merge-Commit übernehmen. Ein fehlender, übersprungener oder fehlerhafter Check ist kein grüner Check. Wenn GitHubs Auto-Merge nicht verfügbar ist, übernimmt der Assistent nach bestätigtem Check selbst. Keine Veröffentlichung, Auflage oder inhaltliche Freigabe dadurch auslösen.

Bücher auf `buch/*`, Arbeitsstände auf `ghostwriter/buch/*`; Reihenpflege auf `ghostwriter/main`. Keine Buch-Branches in `main` mergen. Die Originaldatei `der-suesse-brei-a1-entwurf.md` bleibt als unveränderte Herkunftssicherung erhalten; die überarbeitete Lesefassung liegt im Buch-Branch.
