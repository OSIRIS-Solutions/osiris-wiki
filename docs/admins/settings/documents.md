---
tags:
    - Dokumente
    - Rollen&Rechte
---

# Zentrale Dokumente verwalten

<!-- md:version 3.0.0 -->

In der zentralen Dokumentenbibliothek hinterlegst du Dateien einmalig und verwendest sie über einen stabilen internen Link an mehreren Stellen. Die Verwaltung liegt unter **Dokumente → Zentrale Dokumente verwalten** und erfordert keinen allgemeinen Zugang zum Admin-Bereich.

## Zugriff einrichten

Vergib unter [Rollen und Rechte](../user_roles/roles_rights.md) die benötigten Berechtigungen:

| Recht | Zugriff |
| --- | --- |
| **Zentrale Dokumente sehen** (`documents.central`) | Alle zentralen Dokumente ansehen und herunterladen. |
| **Zentrale Dokumente hochladen, bearbeiten und löschen** (`documents.manage`) | Alle zentralen Dokumente verwalten und lesen. |
| **Dokumentenbrowser sehen** (`documents`) | Den separaten Bereich für verknüpfte Dokumente nutzen. |

So kannst du beispielsweise Kommunikation oder Verwaltung die Dokumentenpflege übertragen. Zentrale Dokumente sind für alle Personen mit dem entsprechenden Leserecht zugänglich.

## Ein Dokument hochladen

1. Öffne **Zentrale Dokumente verwalten → Dokument hochladen**.
2. Gib einen **Titel** ein. Ergänze bei Bedarf **Kurzbeschreibung** (unformatierter Text, maximal 500 Zeichen), **Kategorie** und **Schlagwörter**. Mehrere Schlagwörter trennst du mit Komma oder Semikolon.
3. Wähle unter **Datei** die gewünschte Datei und klicke auf **Dokument hochladen**. Beachte die im Formular angezeigte Größenbegrenzung.

Unterstützt werden PDF, Word (`doc`, `docx`), Excel (`xls`, `xlsx`), PowerPoint (`ppt`, `pptx`), OpenDocument (`odt`, `ods`, `odp`), RTF, TXT, CSV, ZIP sowie JPG/JPEG, PNG und SVG. SVG-Dateien werden beim Abruf als Download ausgeliefert.

## Angaben oder Datei aktualisieren

=== "Metadaten bearbeiten"

    Öffne beim gewünschten Dokument **Metadaten bearbeiten**, passe Titel, Beschreibung, Kategorie oder Schlagwörter an und klicke auf **Änderungen speichern**. Datei und stabiler Link bleiben erhalten.

=== "Datei ersetzen"

    Wähle **Datei ersetzen**, lade unter **Neue Datei** die aktualisierte Datei hoch und bestätige mit **Datei ersetzen**. Titel und Metadaten bleiben erhalten; bestehende Dateilinks führen anschließend zur neuen Datei. Die Verwaltung zeigt den Zeitpunkt und die hochladende Person unter **Letzter Datei-Upload**.

!!! warning "Löschen unterbricht vorhandene Links"
    Das Löschen-Symbol entfernt den gesamten Eintrag samt Datei nach Bestätigung endgültig. Verwende für eine Aktualisierung **Datei ersetzen**, damit verteilte Links weiter funktionieren.

## Dokumente bereitstellen

Öffne die [zentrale Bibliothek](../../users/documents.md) und kopiere den Dateilink über **Link in die Zwischenablage kopieren**. Du kannst ihn beispielsweise in einer Karte des [Ressourcen-Hubs](resource-hub.md) hinterlegen. Empfänger:innen benötigen eine Anmeldung und `documents.central` oder `documents.manage`; der Link macht die Datei nicht öffentlich.

Für eine ganze Auswahl setzt du in der Bibliothek Kategorie-, Dateityp- oder Schlagwortfilter und teilst die Browseradresse.
