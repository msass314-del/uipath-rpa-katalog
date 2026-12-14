# Quellenhinweis

Dieses Projekt ist eine **unveränderte Kopie** eines fremden UiPath-Studio-Projekts. Es steht weiter unter seiner Originallizenz (siehe `LICENSE` in diesem Ordner), nicht unter der MIT-Lizenz des Katalogs.

| Feld | Wert |
|---|---|
| Quelle | https://github.com/Chris1112220/uipath-reframework-invoice-posting |
| Stand (Commit) | [`7b56febf0f789a2650594ea4fdbaa427c7048232`](https://github.com/Chris1112220/uipath-reframework-invoice-posting/tree/7b56febf0f789a2650594ea4fdbaa427c7048232) vom 2026-12-01 |
| Lizenz | MIT (Copyright (c) 2026 Chris Roberts) |
| Autor | Chris Roberts (Profil mit Namen und Beruf, ausführliche README, 7 Commits Okt.–Dez. 2026) |
| Kopiert am | 2026-12-14 |
| Studio-Version laut project.json | 25.10.17.0 (VB, Windows) |

## Was ist das?
REFramework (Dispatcher + Performer): prüft Rechnungen gegen Lieferantenstamm und Bestellungen (3-Way-Match mit Toleranz, Dubletten, negative Beträge, Freigabegrenze), bucht in ein simuliertes Excel-ERP und schreibt einen Laufbericht. Config.xlsx, Log Message, Try Catch/Business Exceptions, Append Range.

## Was wurde geprüft
- `project.json` mit `studioVersion` und .xaml-Dateien vorhanden.
- Alle .xaml enthalten `sap2010:WorkflowViewState.IdRef` und ViewState-Blöcke (von Studio gespeichert).
- Lizenzdatei vorhanden und erlaubt Weiterverwendung (MIT). Der Copyright-Vermerk ist unverändert.
- XAML gelesen und nach HTTP-Requests, Start Process, Invoke Code/PowerShell, Downloads und Registry-Zugriffen durchsucht: nichts davon gefunden. URLs im Projekt: nur Übungsseiten bzw. keine.
- Nach Zugangsdaten und echten Personendaten gesucht: keine echten gefunden (Platzhalter siehe Hinweise).
- Weggelassen wurden lokale Studio-Ordner (`.local`, `.objects`, `.settings`, `.project`, `.tmh`, `.screenshots`, `.storage`) und Binärdateien (.dll/.exe/.nupkg). Sonst ist nichts verändert.

## Hinweise
Alle Daten laut README fiktiv. Im Ordner tools/ liegen Python-Hilfsskripte des Autors (Testdaten mit openpyxl erzeugen, XAML mit lxml statisch prüfen). Sie arbeiten nur lokal und haben keine Netzwerk- oder Prozessaufrufe. Sie werden für den Studio-Lauf nicht gebraucht. Die XAML enthält ViewState/IdRef, aber keine HintSize-Angaben. Siehe Zweifel im ABSCHLUSSBERICHT.

**Nicht ausgeführt:** Beim Aufbau des Katalogs gab es weder Windows noch UiPath Studio. Das Projekt wurde nur gelesen, nicht gestartet.
