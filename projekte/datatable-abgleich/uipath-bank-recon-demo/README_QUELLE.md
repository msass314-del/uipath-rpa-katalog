# Quellenhinweis

Dieses Projekt ist eine **unveränderte Kopie** eines fremden UiPath-Studio-Projekts. Es steht weiter unter seiner Originallizenz (siehe `LICENSE` in diesem Ordner), nicht unter der MIT-Lizenz des Katalogs.

| Feld | Wert |
|---|---|
| Quelle | https://github.com/MikeBladesOnline/uipath-bank-recon-demo |
| Stand (Commit) | [`a0d026ac571daeab838720e703ffade4fbd97ac2`](https://github.com/MikeBladesOnline/uipath-bank-recon-demo/tree/a0d026ac571daeab838720e703ffade4fbd97ac2) vom 2025-12-06 |
| Lizenz | MIT (Copyright (c) 2025 Michael Blades) |
| Autor | Michael Blades (Profil mit Namen und Beruf, README mit Studio-Screenshots) |
| Kopiert am | 2026-12-14 |
| Studio-Version laut project.json | 26.0.181.0 (C#, Windows) |

## Was ist das?
Abgleich Bankauszug gegen ERP-Zahlungen: zwei CSV-Dateien mit Read CSV lesen, Treffer und offene Posten in getrennte Tabellen (Matched/Unmatched) einsortieren, Ergebnis per Write Range nach Excel. Einstellungen aus GlobalConfig.xlsx, Log Message an den Hauptschritten.

## Was wurde geprüft
- `project.json` mit `studioVersion` und .xaml-Dateien vorhanden.
- Alle .xaml enthalten `sap2010:WorkflowViewState.IdRef` und ViewState-Blöcke (von Studio gespeichert).
- Lizenzdatei vorhanden und erlaubt Weiterverwendung (MIT). Der Copyright-Vermerk ist unverändert.
- XAML gelesen und nach HTTP-Requests, Start Process, Invoke Code/PowerShell, Downloads und Registry-Zugriffen durchsucht: nichts davon gefunden. URLs im Projekt: nur Übungsseiten bzw. keine.
- Nach Zugangsdaten und echten Personendaten gesucht: keine echten gefunden (Platzhalter siehe Hinweise).
- Weggelassen wurden lokale Studio-Ordner (`.local`, `.objects`, `.settings`, `.project`, `.tmh`, `.screenshots`, `.storage`) und Binärdateien (.dll/.exe/.nupkg). Sonst ist nichts verändert.

## Hinweise
Daten sind erkennbar fiktiv („Vendor ABC“, „Office Supplies Co“). Keine Try Catch-Blöcke im Projekt.

**Nicht ausgeführt:** Beim Aufbau des Katalogs gab es weder Windows noch UiPath Studio. Das Projekt wurde nur gelesen, nicht gestartet.
