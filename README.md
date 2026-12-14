# uipath-rpa-katalog

Katalog von UiPath-Projekten, die **nachweislich in UiPath Studio erstellt** wurden: XAML mit `sap2010:WorkflowViewState.IdRef` bzw. ViewState-Blöcken und eine `project.json` mit `studioVersion`. Hier wird keine XAML von Hand geschrieben. Alles ist entweder eine unveränderte, lizenzkonforme Kopie oder ein Link auf das Original.

> **Nur Lern- und Beispielprojekte, keine echten Daten.** Die Projekte arbeiten mit Übungsseiten (ACME, RPA-Challenge) und fiktiven Testdaten. Nichts hier ist für den Produktivbetrieb geprüft.

Schwester-Repository mit selbst gebauten Bausteinen: [uipath-rpa-bausteine](https://github.com/msass314-del/uipath-rpa-bausteine)

## Aufbau

| Pfad | Inhalt |
|---|---|
| [KATALOG.md](KATALOG.md) | Tabellen je Kategorie: Projekt, Link, Lizenz, Studio-Version, Kurzbeschreibung, Einsteigereignung, übernommen/verlinkt |
| `projekte/<kategorie>/<name>/` | Unverändert übernommene Projekte, je mit Original-`LICENSE` und `README_QUELLE.md` (Quelle, Commit, Lizenz, Prüfung) |
| [quellen.md](quellen.md) | Alle Quellen mit Link und Lizenz |
| [KANDIDATENPROTOKOLL.md](KANDIDATENPROTOKOLL.md) | Jeder geprüfte Kandidat mit Ergebnis und Grund |
| [ENTSCHEIDUNGEN.md](ENTSCHEIDUNGEN.md) | Auswahlkriterien und wie sie ausgelegt wurden |
| [ABSCHLUSSBERICHT.md](ABSCHLUSSBERICHT.md) | Ergebnis, verworfene Kandidaten, offene Punkte |

Übernommene Projekte:

| Kategorie | Projekt | Lizenz | Studio |
|---|---|---|---|
| web-login | [LoginValidationVendorEntryAutomation](projekte/web-login/LoginValidationVendorEntryAutomation) | MIT | 25.0.172.0 |
| webtabelle | [WorkItemsExtractionToExcelAutomation](projekte/webtabelle/WorkItemsExtractionToExcelAutomation) | MIT | 25.0.172.0 |
| webtabelle | [Invoice-Extraction-OCR-Challenge-RPA](projekte/webtabelle/Invoice-Extraction-OCR-Challenge-RPA) | MIT | 24.2.1.0 |
| formular | [Input-Forms-RPA-Challenge-Classic](projekte/formular/Input-Forms-RPA-Challenge-Classic) | MIT | 23.8.0.0 |
| formular | [AccountRegistrationAutomation](projekte/formular/AccountRegistrationAutomation) | MIT | 25.0.172.0 |
| excel | [ExcelConsolidationAutomation](projekte/excel/ExcelConsolidationAutomation) | MIT | 25.0.172.0 |
| excel | [ExcelDataTableCalculationAndUpdateAutomation](projekte/excel/ExcelDataTableCalculationAndUpdateAutomation) | MIT | 25.0.172.0 |
| datatable-abgleich | [uipath-bank-recon-demo](projekte/datatable-abgleich/uipath-bank-recon-demo) | MIT | 26.0.181.0 |
| csv-text | [TextFileParsingAutomation](projekte/csv-text/TextFileParsingAutomation) | MIT | 25.0.172.0 |
| plausibilitaet | [uipath-reframework-invoice-posting](projekte/plausibilitaet/uipath-reframework-invoice-posting) | MIT | 25.10.17.0 |
| pdf | [PdfTextExtractionAutomation](projekte/pdf/PdfTextExtractionAutomation) | MIT | 25.0.172.0 |

## Projekt in UiPath Studio öffnen

1. Ordner des Projekts herunterladen (z. B. das Repository als ZIP oder per `git clone`).
2. UiPath Studio (Community Edition reicht) starten, **Open** wählen und die `project.json` im Projektordner öffnen.
3. Studio stellt die Pakete aus der `project.json` wieder her (Internet nötig). Einige Projekte verweisen auf Vorschau-Versionen (`-preview`). Falls die nicht mehr verfügbar sind, im Paketmanager eine stabile Version wählen.
4. Bei Web-Projekten muss die UiPath-Browser-Erweiterung aktiv sein. ACME-Projekte brauchen ein eigenes kostenloses Testkonto auf acme-test.uipath.com. Die Zugangsdaten in den XAML sind Platzhalter.
5. Die `README_QUELLE.md` im Projektordner lesen: Dort stehen Besonderheiten.

Studio-Versionen der Projekte reichen von 23.8 bis 26.0. Ältere Studio-Versionen können neuere Projekte meist nicht öffnen.

## Lizenz

Die eigene Dokumentation in diesem Repository steht unter MIT (siehe [LICENSE](LICENSE)). **Jedes Projekt unter `projekte/` behält seine Originallizenz** (die `LICENSE`-Datei im jeweiligen Ordner) und den Copyright-Vermerk des Originalautors.
