# Quellenhinweis

Dieses Projekt ist eine **unveränderte Kopie** eines fremden UiPath-Studio-Projekts. Es steht weiter unter seiner Originallizenz (siehe `LICENSE` in diesem Ordner), nicht unter der MIT-Lizenz des Katalogs.

| Feld | Wert |
|---|---|
| Quelle | https://github.com/MaxineXiong/Input-Forms-RPA-Challenge-Classic |
| Stand (Commit) | [`69eb1759fbbf57c22ad2073ded52899fa97f5822`](https://github.com/MaxineXiong/Input-Forms-RPA-Challenge-Classic/tree/69eb1759fbbf57c22ad2073ded52899fa97f5822) vom 2024-04-18 |
| Lizenz | MIT (Copyright (c) 2023 Maxine Xiong) |
| Autor | Maxine Xiong (Profil mit Namen, 52 öffentliche Repositories, README im Projekt) |
| Kopiert am | 2026-12-14 |
| Studio-Version laut project.json | 23.8.0.0 (VB, Windows) |

## Was ist das?
Klassische RPA-Challenge (rpachallenge.com): challenge.xlsx mit Read Range lesen, je Zeile die Formularfelder mit Type Into füllen und absenden (Classic-Aktivitäten).

## Was wurde geprüft
- `project.json` mit `studioVersion` und .xaml-Dateien vorhanden.
- Alle .xaml enthalten `sap2010:WorkflowViewState.IdRef` und ViewState-Blöcke (von Studio gespeichert).
- Lizenzdatei vorhanden und erlaubt Weiterverwendung (MIT). Der Copyright-Vermerk ist unverändert.
- XAML gelesen und nach HTTP-Requests, Start Process, Invoke Code/PowerShell, Downloads und Registry-Zugriffen durchsucht: nichts davon gefunden. URLs im Projekt: nur Übungsseiten bzw. keine.
- Nach Zugangsdaten und echten Personendaten gesucht: keine echten gefunden (Platzhalter siehe Hinweise).
- Weggelassen wurden lokale Studio-Ordner (`.local`, `.objects`, `.settings`, `.project`, `.tmh`, `.screenshots`, `.storage`) und Binärdateien (.dll/.exe/.nupkg). Sonst ist nichts verändert.

## Hinweise
challenge.xlsx enthält die fiktiven Standarddaten der RPA-Challenge (z. B. „John Smith, IT Solutions“).

**Nicht ausgeführt:** Beim Aufbau des Katalogs gab es weder Windows noch UiPath Studio. Das Projekt wurde nur gelesen, nicht gestartet.
