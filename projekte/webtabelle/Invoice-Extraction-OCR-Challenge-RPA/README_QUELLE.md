# Quellenhinweis

Dieses Projekt ist eine **unveränderte Kopie** eines fremden UiPath-Studio-Projekts. Es steht weiter unter seiner Originallizenz (siehe `LICENSE` in diesem Ordner), nicht unter der MIT-Lizenz des Katalogs.

| Feld | Wert |
|---|---|
| Quelle | https://github.com/MaxineXiong/Invoice-Extraction-OCR-Challenge-RPA |
| Stand (Commit) | [`d62328c6706325942c8be08ce60888542f2d1141`](https://github.com/MaxineXiong/Invoice-Extraction-OCR-Challenge-RPA/tree/d62328c6706325942c8be08ce60888542f2d1141) vom 2024-04-18 |
| Lizenz | MIT (Copyright (c) 2024 Maxine Xiong) |
| Autor | Maxine Xiong (Profil mit Namen, 52 öffentliche Repositories, README im Projekt) |
| Kopiert am | 2026-12-14 |
| Studio-Version laut project.json | 24.2.1.0 (VB, Windows) |

## Was ist das?
Löst die öffentliche RPA-Challenge „Invoice Extraction“ (rpachallengeocr.azurewebsites.net): Rechnungstabelle per Extract Data Table über mehrere Seiten auslesen, Rechnungsbilder per OCR (Google OCR) lesen, Ergebnis mit Write CSV speichern.

## Was wurde geprüft
- `project.json` mit `studioVersion` und .xaml-Dateien vorhanden.
- Alle .xaml enthalten `sap2010:WorkflowViewState.IdRef` und ViewState-Blöcke (von Studio gespeichert).
- Lizenzdatei vorhanden und erlaubt Weiterverwendung (MIT). Der Copyright-Vermerk ist unverändert.
- XAML gelesen und nach HTTP-Requests, Start Process, Invoke Code/PowerShell, Downloads und Registry-Zugriffen durchsucht: nichts davon gefunden. URLs im Projekt: nur Übungsseiten bzw. keine.
- Nach Zugangsdaten und echten Personendaten gesucht: keine echten gefunden (Platzhalter siehe Hinweise).
- Weggelassen wurden lokale Studio-Ordner (`.local`, `.objects`, `.settings`, `.project`, `.tmh`, `.screenshots`, `.storage`) und Binärdateien (.dll/.exe/.nupkg). Sonst ist nichts verändert.

## Hinweise
Arbeitet nur über die Browser-Oberfläche mit der öffentlichen Challenge-Seite, keine HTTP-Aufrufe im Hintergrund. output.csv enthält die fiktiven Challenge-Daten (z. B. „Sit Amet Corp“).

**Nicht ausgeführt:** Beim Aufbau des Katalogs gab es weder Windows noch UiPath Studio. Das Projekt wurde nur gelesen, nicht gestartet.
