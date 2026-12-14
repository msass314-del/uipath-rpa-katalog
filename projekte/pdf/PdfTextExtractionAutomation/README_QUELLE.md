# Quellenhinweis

Dieses Projekt ist eine **unveränderte Kopie** eines fremden UiPath-Studio-Projekts. Es steht weiter unter seiner Originallizenz (siehe `LICENSE` in diesem Ordner), nicht unter der MIT-Lizenz des Katalogs.

| Feld | Wert |
|---|---|
| Quelle | https://github.com/VickyMercer/UiPath-Automation-Portfolio (Unterordner `PdfTextExtractionAutomation`) |
| Stand (Commit) | [`aded96eca33aa832f577c364b2168b9ec4bc3b80`](https://github.com/VickyMercer/UiPath-Automation-Portfolio/tree/aded96eca33aa832f577c364b2168b9ec4bc3b80/PdfTextExtractionAutomation) vom 2026-09-03 |
| Lizenz | MIT (Copyright (c) 2026 VickyMercer) |
| Autor | VickyMercer (GitHub-Konto seit 2021, 33 Commits im Repository, je Projekt eine README) |
| Kopiert am | 2026-12-14 |
| Studio-Version laut project.json | 25.0.172.0 (VB, Windows) |

## Was ist das?
Read PDF Text auf eine Beispiel-PDF (Global Climate Change.pdf), Ergebnis mit Write Text File speichern, Message Box.

## Was wurde geprüft
- `project.json` mit `studioVersion` und .xaml-Dateien vorhanden.
- Alle .xaml enthalten `sap2010:WorkflowViewState.IdRef` und ViewState-Blöcke (von Studio gespeichert).
- Lizenzdatei vorhanden und erlaubt Weiterverwendung (MIT). Der Copyright-Vermerk ist unverändert.
- XAML gelesen und nach HTTP-Requests, Start Process, Invoke Code/PowerShell, Downloads und Registry-Zugriffen durchsucht: nichts davon gefunden. URLs im Projekt: nur Übungsseiten bzw. keine.
- Nach Zugangsdaten und echten Personendaten gesucht: keine echten gefunden (Platzhalter siehe Hinweise).
- Weggelassen wurden lokale Studio-Ordner (`.local`, `.objects`, `.settings`, `.project`, `.tmh`, `.screenshots`, `.storage`) und Binärdateien (.dll/.exe/.nupkg). Sonst ist nichts verändert.

## Hinweise
project.json listet zusätzlich GSuite-, Mail- und Office365-Pakete, die der Workflow nicht nutzt (Projektname „Email1“). Beim Öffnen in Studio werden sie trotzdem wiederhergestellt.

**Nicht ausgeführt:** Beim Aufbau des Katalogs gab es weder Windows noch UiPath Studio. Das Projekt wurde nur gelesen, nicht gestartet.
