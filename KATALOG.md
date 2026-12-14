# Katalog

Stand: 14.12.2026. Alle Angaben stammen aus den gelesenen Dateien (`project.json`, LICENSE, XAML) zum genannten Commit. **Nichts davon wurde ausgeführt** (kein Windows/Studio beim Aufbau). Einige Projekte passen in mehrere Kategorien und stehen dann mehrfach in der Tabelle.

„übernommen“ heißt: unverändert kopiert unter `projekte/`, mit Originallizenz und `README_QUELLE.md`. „verlinkt“ heißt: nicht kopiert. Der Grund steht in der Spalte.

## 1. Web-Login
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [LoginValidationVendorEntryAutomation](projekte/web-login/LoginValidationVendorEntryAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/LoginValidationVendorEntryAutomation) | MIT | 25.0.172.0 | Anmeldung an der offiziellen UiPath-Übungsseite ACME (acme-test.uipath.com), Prüfung des Anmeldestatus (Check App State), danach Lieferantendaten eintragen. | ja | übernommen |
| [WorkItemsExtractionToExcelAutomation](projekte/webtabelle/WorkItemsExtractionToExcelAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/WorkItemsExtractionToExcelAutomation) | MIT | 25.0.172.0 | Enthält ebenfalls den ACME-Login (siehe Webtabelle). | ja | übernommen |
| ReusableComponents-Samples (UiPath.ACME_ObjectRepository) | https://github.com/UiPath-Services/ReusableComponents-Samples | keine Lizenzdatei | 20.10.2.0 | Offizielle Beispiel-Library mit wiederverwendbaren UI-Komponenten (u. a. Login) für die ACME-Übungsseite. | nein | verlinkt (keine Lizenz) |
| GenerateYearlyReportForVendor | https://github.com/EllianAbe/GenerateYearlyReportForVendor | MIT | 23.6.1.0 | Academy-Übung mit REFramework (Dispatcher/Performer) auf der ACME-Seite. | nein | verlinkt (private E-Mail-Adresse im XAML, je Projekt 4,8–7,8 MB) |

## 2. Webtabelle auslesen
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [WorkItemsExtractionToExcelAutomation](projekte/webtabelle/WorkItemsExtractionToExcelAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/WorkItemsExtractionToExcelAutomation) | MIT | 25.0.172.0 | Anmeldung an ACME, Work-Items-Liste per Extract Table Data (NExtractData, mit Blättern) auslesen und mit Write Range in WorkItems.xlsx schreiben. | ja | übernommen |
| [Invoice-Extraction-OCR-Challenge-RPA](projekte/webtabelle/Invoice-Extraction-OCR-Challenge-RPA) | [Original](https://github.com/MaxineXiong/Invoice-Extraction-OCR-Challenge-RPA/tree/d62328c6706325942c8be08ce60888542f2d1141) | MIT | 24.2.1.0 | Löst die öffentliche RPA-Challenge „Invoice Extraction“ (rpachallengeocr.azurewebsites.net): Rechnungstabelle per Extract Data Table über mehrere Seiten auslesen, Rechnungsbilder per OCR (Google OCR) lesen, Ergebnis mit Write CSV speichern. | nein | übernommen |

## 3. Download abwarten
> Kein qualifizierendes Projekt gefunden. Kein Kandidat hat alle Kriterien erfüllt. Der einzige technisch passende Kandidat mit Get Last Downloaded File (DumaliWeerasinghe/UiPath-RPA-Challenge) wurde verworfen, weil die Herkunft nicht nachvollziehbar ist (siehe KANDIDATENPROTOKOLL.md). Offizielle Doku: https://docs.uipath.com/activities/other/latest/workflow/get-last-downloaded-file

## 4. Formular ausfüllen
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [Input-Forms-RPA-Challenge-Classic](projekte/formular/Input-Forms-RPA-Challenge-Classic) | [Original](https://github.com/MaxineXiong/Input-Forms-RPA-Challenge-Classic/tree/69eb1759fbbf57c22ad2073ded52899fa97f5822) | MIT | 23.8.0.0 | Klassische RPA-Challenge (rpachallenge.com): challenge.xlsx mit Read Range lesen, je Zeile die Formularfelder mit Type Into füllen und absenden (Classic-Aktivitäten). | ja | übernommen |
| [AccountRegistrationAutomation](projekte/formular/AccountRegistrationAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/AccountRegistrationAutomation) | MIT | 25.0.172.0 | Füllt das Registrierungsformular der ACME-Übungsseite aus (Type Into, Click) und protokolliert mit Log Message. | ja | übernommen |
| [LoginValidationVendorEntryAutomation](projekte/web-login/LoginValidationVendorEntryAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/LoginValidationVendorEntryAutomation) | MIT | 25.0.172.0 | Trägt nach dem Login Lieferantendaten in ein Formular ein. | ja | übernommen |
| RPA-Challenge (UiPath TAM Team) | https://github.com/UiPath-TAM-Team/RPA-Challenge | keine Lizenzdatei | 19.8.0.0 | Daten aus Excel in die Formularfelder von rpachallenge.com eintragen. | ja | verlinkt (keine Lizenz) |

## 5. Excel lesen / schreiben / Zeile anhängen
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [ExcelConsolidationAutomation](projekte/excel/ExcelConsolidationAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/ExcelConsolidationAutomation) | MIT | 25.0.172.0 | For Each File in Folder über Input/*.xlsx, Read Range, Merge Data Table, Filter Data Table, Gehalt +2 % je Zeile, Write Range in Output/HR Report.xlsx. | ja | übernommen |
| [ExcelDataTableCalculationAndUpdateAutomation](projekte/excel/ExcelDataTableCalculationAndUpdateAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/ExcelDataTableCalculationAndUpdateAutomation) | MIT | 25.0.172.0 | Read Range aus VegetablesProduction.xlsx, Spalte per Add Data Column ergänzen, Gesamtwert je Zeile berechnen, mit Write Range in ein neues Blatt schreiben. | ja | übernommen |
| [uipath-reframework-invoice-posting](projekte/plausibilitaet/uipath-reframework-invoice-posting) | [Original](https://github.com/Chris1112220/uipath-reframework-invoice-posting/tree/7b56febf0f789a2650594ea4fdbaa427c7048232) | MIT | 25.10.17.0 | Zeile anhängen: nutzt Append Range für Journal und Laufbericht (Details unter Plausibilitätsprüfung). | nein | übernommen |
| [Input-Forms-RPA-Challenge-Classic](projekte/formular/Input-Forms-RPA-Challenge-Classic) | [Original](https://github.com/MaxineXiong/Input-Forms-RPA-Challenge-Classic/tree/69eb1759fbbf57c22ad2073ded52899fa97f5822) | MIT | 23.8.0.0 | Excel lesen: Read Range auf challenge.xlsx. | ja | übernommen |
| CodedExcelDemo (codedautomations-samples, offiziell) | https://github.com/UiPath/codedautomations-samples/tree/main/CodedExcelDemo | MIT | 24.4.0.0 | Excel-Operationen als Coded Automation (C#): lesen, filtern, Pivot, Arbeitsmappen. | nein | verlinkt (Logik in C#, enthält .xlsm mit Makro) |
| Personal-Date-Reminder (UiPath TAM Team) | https://github.com/UiPath-TAM-Team/Personal-Date-Reminder | keine Lizenzdatei | 20.10.4.0 | Termine aus einer Excel-Tabelle lesen und per Message Box erinnern. | ja | verlinkt (keine Lizenz) |

## 6. CSV und Textdateien
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [uipath-bank-recon-demo](projekte/datatable-abgleich/uipath-bank-recon-demo) | [Original](https://github.com/MikeBladesOnline/uipath-bank-recon-demo/tree/a0d026ac571daeab838720e703ffade4fbd97ac2) | MIT | 26.0.181.0 | CSV lesen: zwei CSV-Dateien mit Read CSV (Details unter DataTable abgleichen). | nein | übernommen |
| [Invoice-Extraction-OCR-Challenge-RPA](projekte/webtabelle/Invoice-Extraction-OCR-Challenge-RPA) | [Original](https://github.com/MaxineXiong/Invoice-Extraction-OCR-Challenge-RPA/tree/d62328c6706325942c8be08ce60888542f2d1141) | MIT | 24.2.1.0 | CSV schreiben: Ergebnis mit Write CSV. | nein | übernommen |
| [TextFileParsingAutomation](projekte/csv-text/TextFileParsingAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/TextFileParsingAutomation) | MIT | 25.0.172.0 | Read Text File (EmployeeDetails.txt) und Zerlegen des Texts mit Text to Left/Right und Modify Text; Ausgabe per Log Message. | ja | übernommen |
| UiPath-Automation-Workflows | https://github.com/tusharRaghuwanshi43/UiPath-Automation-Workflows | MIT | 26.0.195.0 | Sammlung von 33 Workflows (Read CSV, Join Data Tables, Move File, Extract Table Data usw.). | nein | verlinkt (echte private E-Mail-Adressen, externe Webseiten) |

## 7. DataTable filtern / sortieren / abgleichen
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [ExcelConsolidationAutomation](projekte/excel/ExcelConsolidationAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/ExcelConsolidationAutomation) | MIT | 25.0.172.0 | Filtern: Filter Data Table und Merge Data Table. | ja | übernommen |
| [uipath-bank-recon-demo](projekte/datatable-abgleich/uipath-bank-recon-demo) | [Original](https://github.com/MikeBladesOnline/uipath-bank-recon-demo/tree/a0d026ac571daeab838720e703ffade4fbd97ac2) | MIT | 26.0.181.0 | Abgleich Bankauszug gegen ERP-Zahlungen: zwei CSV-Dateien mit Read CSV lesen, Treffer und offene Posten in getrennte Tabellen (Matched/Unmatched) einsortieren, Ergebnis per Write Range nach Excel. Einstellungen aus GlobalConfig.xlsx, Log Message an den Hauptschritten. | nein | übernommen |
| UiPath-Automation-Workflows | https://github.com/tusharRaghuwanshi43/UiPath-Automation-Workflows | MIT | 26.0.195.0 | Enthält u. a. Join Data Tables (3×). | nein | verlinkt (echte private E-Mail-Adressen, externe Webseiten) |

> **Sortieren:** Kein übernommenes Projekt nutzt Sort Data Table. Dafür wurde kein qualifizierendes Projekt gefunden.

## 8. Plausibilitätsprüfung
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [uipath-reframework-invoice-posting](projekte/plausibilitaet/uipath-reframework-invoice-posting) | [Original](https://github.com/Chris1112220/uipath-reframework-invoice-posting/tree/7b56febf0f789a2650594ea4fdbaa427c7048232) | MIT | 25.10.17.0 | REFramework (Dispatcher + Performer): prüft Rechnungen gegen Lieferantenstamm und Bestellungen (3-Way-Match mit Toleranz, Dubletten, negative Beträge, Freigabegrenze), bucht in ein simuliertes Excel-ERP und schreibt einen Laufbericht. Config.xlsx, Log Message, Try Catch/Business Exceptions, Append Range. | nein | übernommen |

## 9. Ordner abarbeiten
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [ExcelConsolidationAutomation](projekte/excel/ExcelConsolidationAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/ExcelConsolidationAutomation) | MIT | 25.0.172.0 | For Each File in Folder über alle Excel-Dateien im Input-Ordner. | ja | übernommen |

## 10. Dateien verschieben / archivieren
> Kein qualifizierendes Projekt gefunden. Der einzige Kandidat (althameez-01/File-and-Folder-Organization-Bot, For Each + Move File) wurde verworfen. Im Repository liegt eine PDF mit echten Namen und Matrikelnummern, und die README beschreibt deutlich mehr, als der Workflow enthält. Archivieren mit Zeitstempel kommt in keinem geprüften Projekt vor.

## 11. Try Catch / Retry, Logging, Konfiguration (REFramework-Muster)
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [uipath-reframework-invoice-posting](projekte/plausibilitaet/uipath-reframework-invoice-posting) | [Original](https://github.com/Chris1112220/uipath-reframework-invoice-posting/tree/7b56febf0f789a2650594ea4fdbaa427c7048232) | MIT | 25.10.17.0 | REFramework-basiert: 17 Try Catch, Business Exceptions, Config.xlsx (inkl. MaxRetryNumber), Log Message an allen Schritten. | nein | übernommen |
| [uipath-bank-recon-demo](projekte/datatable-abgleich/uipath-bank-recon-demo) | [Original](https://github.com/MikeBladesOnline/uipath-bank-recon-demo/tree/a0d026ac571daeab838720e703ffade4fbd97ac2) | MIT | 26.0.181.0 | Konfiguration aus GlobalConfig.xlsx, Log Message (ohne Try Catch). | nein | übernommen |
| UiPath ReFrameWork (offiziell) | https://github.com/UiPath/ReFrameWork | MIT | Branch `master`: keine Angabe (alte project.json von 2016); Branch `reframework-windows-24.10`: 20.4.1.0 | Offizielles Robotic Enterprise Framework: Config.xlsx-Muster, Zustandsautomat, Try Catch, Wiederholungen, Logging. | nein | verlinkt (Framework, Regel: nur verlinken) |
| UiPath StudioTemplates – REFramework (offiziell) | https://github.com/UiPath-Services/StudioTemplates | keine Lizenzdatei | 26.0.200.0 (REFramework pt4, VB) | Aktuelle offizielle Studio-Vorlagen, u. a. REFramework für Windows/Portable. | nein | verlinkt (keine Lizenz) |
| UiPath-REFramework-TabularData-VB | https://github.com/ShonHarsh/UiPath-REFramework-TabularData-VB | MIT | 24.4.0.0 | REFramework-Variante, die Tabellendaten statt Queue verarbeitet. | nein | verlinkt (Framework-Variante) |
| UiPath-REFramework-QueueData-VB | https://github.com/ShonHarsh/UiPath-REFramework-QueueData-VB | MIT | 24.4.0.0 | REFramework-Variante mit Queue-Datenquelle. | nein | verlinkt (Framework-Variante) |

> **Retry Scope:** Keines der übernommenen Projekte nutzt die Aktivität Retry Scope. Wiederholungen laufen dort über die REFramework-Logik (MaxRetryNumber).

## 12. PDF-Text
| Projektname | Link | Lizenz | Studio-Version (laut project.json) | Kurzbeschreibung | Einsteigergeeignet | übernommen/verlinkt |
|---|---|---|---|---|---|---|
| [PdfTextExtractionAutomation](projekte/pdf/PdfTextExtractionAutomation) | [Original](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/PdfTextExtractionAutomation) | MIT | 25.0.172.0 | Read PDF Text auf eine Beispiel-PDF (Global Climate Change.pdf), Ergebnis mit Write Text File speichern, Message Box. | ja | übernommen |
| pdf-scraper-bot | https://github.com/AlvinOctaH/pdf-scraper-bot | MIT | 24.2.1.0 | Rechnungsdaten aus einem Ordner mit PDFs auslesen und per Append Range nach Excel schreiben. | ja | verlinkt (Beispiel-PDFs mit echt wirkender Kontakt-E-Mail) |
| Prebuilts_AddBookmarksToPdf (UiPath Services) | https://github.com/UiPath-Services/Prebuilts_AddBookmarksToPdf | MIT | 19.10.1.0 | Lesezeichen in PDF-Dateien anlegen (REFramework-basiert). | nein | verlinkt (Start Process, Links auf internes UiPath-SharePoint, letzter Commit 2021) |

## 13. E-Mail-Entwurf
> Kein qualifizierendes Projekt gefunden. Kein geprüftes Projekt erstellt einen E-Mail-Entwurf, ohne zu senden. Die gefundenen Mail-Projekte versenden direkt oder enthalten echte Adressen (siehe KANDIDATENPROTOKOLL.md).
