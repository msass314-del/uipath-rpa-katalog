# Entscheidungen

## Kriterien und ihre Auslegung
Ein Projekt wird **übernommen** (kopiert), wenn alle Punkte zutreffen. Fehlt nur die Lizenz oder ist das Projekt zu groß bzw. ein Framework, wird es **verlinkt**. Sonst wird es **verworfen**.

1. **project.json und .xaml vorhanden.** Die project.json muss im Projektordner liegen, nicht nur in .local/.
2. **Von Studio gespeichert.** Jede .xaml enthält `sap2010:WorkflowViewState.IdRef` und ViewState-Blöcke, und die project.json hat `studioVersion`. Das ist ein starkes Indiz, aber kein Beweis: Auch ein Generator könnte diese Attribute schreiben. Wo es Zweifel gab, steht das in der README_QUELLE bzw. im Abschlussbericht.
3. **Lizenz.** Nur MIT, Apache-2.0 oder BSD gelten. Maßgeblich ist die LICENSE-Datei im Repository. Ohne Lizenzdatei wird nur verlinkt. Liegt ein Projekt im Unterordner eines Sammel-Repositories, wird die LICENSE aus dem Repository-Root in den Projektordner kopiert.
4. **Herkunft.** Offizielle UiPath-Organisationen gelten als vertrauenswürdig, auch bei älteren Commits. Andere Repositories brauchen einen nachvollziehbaren Autor (Profil mit Namen oder ein länger bestehendes Konto mit mehreren Projekten), Dokumentation (README) und einen Commit nach dem 14.12.2023. Konten, die am selben Tag wie das Repository angelegt wurden und weder Namen noch weitere Projekte haben, gelten als nicht nachvollziehbar.
5. **Keine verdächtigen Inhalte.** Verworfen wird bei HTTP Request zu fremden Servern, Downloads per Code, Start Process, Invoke Code/PowerShell oder Registry-Zugriffen. Browser-Automatisierung gegen bekannte öffentliche Übungsseiten (ACME, RPA-Challenge) ist erlaubt. Sie ist der Zweck der Beispiele.
6. **Keine echten Daten.** Echt wirkende private E-Mail-Adressen, Namen mit Matrikelnummern oder echte Firmenkontakte führen zu Verwerfen bzw. nur Verlinken. Offensichtliche Platzhalter (`your_email@example.com`, John Doe) sind in Ordnung und werden in der README_QUELLE genannt.

## Weitere Entscheidungen
- **Frameworks nur verlinkt:** Das offizielle REFramework und REFramework-Varianten werden verlinkt, nicht kopiert (Vorgabe). Konkrete Projekte, die auf dem REFramework aufbauen und klein sind (< 1 MB, z. B. invoice-posting), werden übernommen.
- **Unverändert kopiert:** Es wurden nur lokale Studio-Ordner (.local, .objects, .settings, .project, .tmh, .screenshots, .storage, .entities) und Binärdateien (.dll/.exe/.nupkg) weggelassen. Projektinterne .gitignore-Dateien (invoice-posting) bleiben erhalten.
- **Ordnerstruktur:** Jedes Projekt liegt in der Kategorie, die es am besten zeigt. In KATALOG.md steht es zusätzlich in allen weiteren passenden Kategorien.
- **Einsteigergeeignet:** „ja“ bei einem einzelnen, gut lesbaren Workflow ohne Framework. „nein“ bei REFramework, mehreren Workflows, C#, OCR oder Coded Automations.
- **Lücken werden nicht gefüllt:** Für Download abwarten, Sortieren, Archivieren mit Zeitstempel und E-Mail-Entwurf gab es kein qualifizierendes Projekt. Diese Lücken sind dokumentiert, statt sie mit selbst geschriebener XAML zu füllen.
- **Nicht ausgeführt:** Ohne Windows/Studio ist nichts gestartet worden. Die Bewertung beruht auf dem Lesen der Dateien.
