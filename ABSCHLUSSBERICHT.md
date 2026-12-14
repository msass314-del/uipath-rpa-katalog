# Abschlussbericht

**Repository:** https://github.com/msass314-del/uipath-rpa-katalog (öffentlich)
**Stand:** 14.12.2026

## Ergebnis in Kürze
- 46 Repositories geprüft (Liste mit Gründen: [KANDIDATENPROTOKOLL.md](KANDIDATENPROTOKOLL.md)).
- **11 Projekte aus 5 Repositories übernommen** (unverändert, mit Originallizenz und README_QUELLE.md).
- **12 Repositories nur verlinkt** (keine Lizenz, Framework oder Einschränkung bei Daten/Inhalten).
- **29 Kandidaten verworfen.**
- **Nichts ausgeführt:** Beim Aufbau gab es kein Windows und kein UiPath Studio. Alle Bewertungen beruhen auf dem Lesen der Dateien.

## Übernommene Projekte
| Projekt | Quelle | Lizenz | Studio | Kategorien |
|---|---|---|---|---|
| [LoginValidationVendorEntryAutomation](projekte/web-login/LoginValidationVendorEntryAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/LoginValidationVendorEntryAutomation) | MIT | 25.0.172.0 | Web-Login, Formular ausfüllen |
| [WorkItemsExtractionToExcelAutomation](projekte/webtabelle/WorkItemsExtractionToExcelAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/WorkItemsExtractionToExcelAutomation) | MIT | 25.0.172.0 | Webtabelle auslesen, Web-Login, Excel schreiben |
| [Invoice-Extraction-OCR-Challenge-RPA](projekte/webtabelle/Invoice-Extraction-OCR-Challenge-RPA) | [MaxineXiong/Invoice-Extraction-OCR-Challenge-RPA](https://github.com/MaxineXiong/Invoice-Extraction-OCR-Challenge-RPA/tree/d62328c6706325942c8be08ce60888542f2d1141) | MIT | 24.2.1.0 | Webtabelle auslesen, CSV schreiben |
| [Input-Forms-RPA-Challenge-Classic](projekte/formular/Input-Forms-RPA-Challenge-Classic) | [MaxineXiong/Input-Forms-RPA-Challenge-Classic](https://github.com/MaxineXiong/Input-Forms-RPA-Challenge-Classic/tree/69eb1759fbbf57c22ad2073ded52899fa97f5822) | MIT | 23.8.0.0 | Formular ausfüllen, Excel lesen |
| [AccountRegistrationAutomation](projekte/formular/AccountRegistrationAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/AccountRegistrationAutomation) | MIT | 25.0.172.0 | Formular ausfüllen |
| [ExcelConsolidationAutomation](projekte/excel/ExcelConsolidationAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/ExcelConsolidationAutomation) | MIT | 25.0.172.0 | Excel lesen/schreiben, DataTable filtern, Ordner abarbeiten |
| [ExcelDataTableCalculationAndUpdateAutomation](projekte/excel/ExcelDataTableCalculationAndUpdateAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/ExcelDataTableCalculationAndUpdateAutomation) | MIT | 25.0.172.0 | Excel lesen/schreiben |
| [uipath-bank-recon-demo](projekte/datatable-abgleich/uipath-bank-recon-demo) | [MikeBladesOnline/uipath-bank-recon-demo](https://github.com/MikeBladesOnline/uipath-bank-recon-demo/tree/a0d026ac571daeab838720e703ffade4fbd97ac2) | MIT | 26.0.181.0 | DataTable abgleichen, CSV lesen, Konfiguration, Logging |
| [TextFileParsingAutomation](projekte/csv-text/TextFileParsingAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/TextFileParsingAutomation) | MIT | 25.0.172.0 | Textdatei lesen |
| [uipath-reframework-invoice-posting](projekte/plausibilitaet/uipath-reframework-invoice-posting) | [Chris1112220/uipath-reframework-invoice-posting](https://github.com/Chris1112220/uipath-reframework-invoice-posting/tree/7b56febf0f789a2650594ea4fdbaa427c7048232) | MIT | 25.10.17.0 | Plausibilitätsprüfung, Try Catch / Fehlerbehandlung, Logging, Konfiguration, Excel Zeile anhängen |
| [PdfTextExtractionAutomation](projekte/pdf/PdfTextExtractionAutomation) | [VickyMercer/UiPath-Automation-Portfolio](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/PdfTextExtractionAutomation) | MIT | 25.0.172.0 | PDF-Text |

## Abdeckung je Kategorie
| Kategorie | übernommen | verlinkt |
|---|---|---|
| Web-Login | LoginValidationVendorEntry, WorkItemsExtraction | ReusableComponents-Samples, GenerateYearlyReportForVendor |
| Webtabelle auslesen | WorkItemsExtraction, Invoice-Extraction-OCR | – |
| Download abwarten | **keins** | – |
| Formular ausfüllen | Input-Forms-RPA-Challenge-Classic, AccountRegistration | RPA-Challenge (TAM) |
| Excel lesen/schreiben/Zeile anhängen | ExcelConsolidation, ExcelDataTableCalculation, invoice-posting (Append Range) | CodedExcelDemo, Personal-Date-Reminder |
| CSV / Text | bank-recon-demo (Read CSV), Invoice-Extraction-OCR (Write CSV), TextFileParsing | UiPath-Automation-Workflows |
| DataTable filtern / sortieren / abgleichen | ExcelConsolidation (Filter), bank-recon-demo (Abgleich); **Sortieren: keins** | UiPath-Automation-Workflows (Join) |
| Plausibilitätsprüfung | invoice-posting | – |
| Ordner abarbeiten | ExcelConsolidation | – |
| Dateien archivieren | **keins** | – |
| Try Catch / Retry, Logging, Config | invoice-posting, bank-recon-demo (Config/Logging); **Retry Scope: keins** | ReFrameWork, StudioTemplates, 2× ShonHarsh-REFramework |
| PDF-Text | PdfTextExtraction | pdf-scraper-bot, Prebuilts_AddBookmarksToPdf |
| E-Mail-Entwurf | **keins** | – |

## Verworfene Kandidaten (Hauptgründe)
- **Keine project.json / kein Studio-Projekt:** Document-Processing-Code-Samples, mobile-automation-samples, UIpath-projects, UiPath-Snippets, browser-kit snippets, Code_Examples_for_UiPath, rpa-automation-toolkit.
- **Verdächtige Inhalte:** SalesDataAutomation (HTTP-Download von Google Docs), RPAChallengewithReFramework (PowerShell/Registry/Download), LazyFramework (Invoke Code/PowerShell/Start Process), Enhanced-REFramework (PowerShell), CalculateClientSecurityHash (externe Webseite plus private E-Mail).
- **Echte Personendaten:** Gmail-Automation-RPA (private E-Mail-Adressen), File-and-Folder-Organization-Bot (PDF mit Namen und Matrikelnummern).
- **Herkunft nicht nachvollziehbar:** UiPath-RPA-Challenge (DumaliWeerasinghe), Technical-Assessment (dawinn-j).
- **Zu alt (letzter Commit vor 12/2023, nicht offiziell):** Flinders.Helpers, Flinders.Foundation, Enhanced-REFramework, vietqr_get_statement.
- **Sonstiges:** REFramework-Kopie durch Dritte, committete DLLs (RPAChallengeREF, UiPath-RPA-Projects), unfertige oder leere Projekte (rpa_AIE, Library-Tools), keine Lizenz und Versand statt Entwurf (Send-Customized-Emails), zu groß zum Prüfen (UiPathIn30Days), externer Dienst ChatGPT (chatgpt-emailer).

## Offene Punkte
1. **Nichts ausgeführt.** Jedes Projekt sollte einmal in Studio geöffnet werden: Pakete wiederherstellen, Workflow Analyzer laufen lassen, Testlauf.
2. **Lücken:** Für *Download abwarten*, *Sortieren (Sort Data Table)*, *Dateien archivieren mit Zeitstempel*, *Retry Scope* und *E-Mail-Entwurf* gibt es kein qualifizierendes Projekt.
3. **Vorschau-Pakete:** Einige project.json verweisen auf `-preview`-Paketversionen (z. B. Input-Forms, Invoice-Extraction, AccountRegistration, WorkItemsExtraction). Die sind beim Wiederherstellen eventuell nicht mehr verfügbar.
4. **Platzhalter-Zugangsdaten** stehen im Klartext in den ACME-Projekten. Vor der Nutzung durch eigene Testkonten ersetzen, am besten per Credential-Asset.
5. **UiPath Marketplace und Academy** wurden nicht ausgewertet: Downloads gibt es dort nur nach Anmeldung, und die Lizenzbedingungen sind je Komponente zu prüfen.

## Zweifel
- **invoice-posting (Chris Roberts):** IdRef und ViewState sind vorhanden, aber es fehlen die sonst üblichen HintSize-Angaben, und im Repo liegt ein Python-Skript, das die XAML statisch prüft. Laut README in Studio 25.10 gebaut. Ein letzter Beweis für die Studio-Herkunft ist das nicht. Bitte beim ersten Öffnen in Studio bestätigen.
- **VickyMercer-Portfolio:** Das Konto hat keinen Klarnamen im Profil. Es besteht aber seit 2021, das Repository hat 33 Commits, und jedes Projekt hat eine README. Als ausreichend nachvollziehbar gewertet.
- **Download abwarten:** Das einzige technisch passende Projekt wurde nur wegen der Herkunft verworfen. Wer das anders gewichtet, kann es nachträglich verlinken.

## Empfehlungen
1. Die übernommenen Projekte in Studio öffnen und testen, Ergebnis je README_QUELLE.md nachtragen.
2. Lücken mit offiziellen Quellen schließen, z. B. Beispiele aus der UiPath Academy oder dem Marketplace (nach Lizenzprüfung) bzw. eigene, in Studio gebaute Projekte.
3. Den Katalog halbjährlich mit derselben Suche aktualisieren. Das Kandidatenprotokoll zeigt die Kriterien.

## Übernommene fremde Inhalte
Siehe Tabelle „Übernommene Projekte“ oben sowie [quellen.md](quellen.md). Alle übernommenen Inhalte stehen unter MIT. Die Copyright-Vermerke der Autoren sind in den jeweiligen LICENSE-Dateien erhalten. Eine NOTICE-Datei gab es in keinem übernommenen Repository.
