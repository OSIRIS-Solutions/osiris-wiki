---
tags:
    - Einstellungen
    - Sprachen
    - Mehrsprachigkeit
---

# Sprachen und mehrsprachige Inhalte

<!-- md:version 3.0.0 -->

Unter **Administration → Sprachen** (`/admin/languages`) bestimmst du die angebotenen Sprachen und passt Oberflächentexte für eure Einrichtung an. Dafür ist der Zugang zur Administration (`admin.see`) erforderlich.

## Sprachen aktivieren

Die Seite bietet für jede Sprache eine Karte mit **Aktiv**, der Anzahl eigener Übersetzungen und dem Link zum Überschreiben der Texte. Markiere die gewünschten Sprachen und klicke auf **Speichern**.

| Anzeige auf der Sprachseite | Sprache | Kürzel |
| --- | --- | --- |
| English | Englisch | `en` |
| Deutsch | Deutsch | `de` |
| Italiano | Italienisch | `it` |
| 日本語 | Japanisch | `ja` |
| Español | Spanisch | `es` |
| Français | Französisch | `fr` |
| Polski | Polnisch | `pl` |
| Nederlands | Niederländisch | `nl` |
| Português (Portugal) | Portugiesisch (Portugal) | `pt` |
| Українська | Ukrainisch | `uk` |

Die aktivierten Sprachen stehen für die Sprachauswahl der Oberfläche und für mehrsprachige Inhaltsfelder bereit. Englisch bleibt die Ausgangssprache der Inhaltsfelder. Bereits gespeicherte Übersetzungen werden im jeweiligen Sprachfeld zusätzlich angeboten, auch wenn ihre Sprache aktuell nicht aktiviert ist.

!!! info "Fehlende Übersetzungen"
    Fehlende Oberflächentexte werden auf die englische Ausgangssprache zurückgeführt. Einzelne Bereiche verwenden weiterhin deutsch- und englischsprachige Texte. Die Aktivierung einer Sprache übersetzt vorhandene Inhalte nicht automatisch.

## Einrichtungsspezifische Beschriftungen

1. Öffne bei der gewünschten Sprache die Bearbeitung eigener Übersetzungen.
2. Suche in der Schlüsselauswahl nach einem Sprachschlüssel oder seinem Ausgangstext und füge ihn hinzu.
3. Trage die gewünschte Formulierung ein und speichere die Änderungen.

So kannst du beispielsweise die Bezeichnung für Forschungsinfrastrukturen oder Forschungsbereiche an euren Sprachgebrauch anpassen. Die Tabelle zeigt Schlüssel, Standardübersetzung und eigenen Text. Anpassungen gelten je Sprache für die gesamte Einrichtung und werden getrennt von den mitgelieferten Sprachdateien gespeichert. **Auf Standard zurücksetzen** entfernt die eigene Übersetzung dieses Schlüssels.

!!! warning "Platzhalter erhalten"
    Übernimm angezeigte Platzhalter wie `{{count}}` unverändert. Sie werden bei der Anzeige durch Werte ersetzt. Eigene Übersetzungen sind reine Texte ohne HTML; nicht unterstützte Einträge werden nicht zur Bearbeitung angeboten.

Beschriftungen einzelner Formularfelder passt du direkt im [Formular-Builder](../content/forms.md) an. Das ist sinnvoll, wenn eine Bezeichnung nur in einem bestimmten Formular gelten soll.

## Mehrsprachige Datenfelder verwenden

Sprachfelder speichern mehrere Texte für dieselbe Angabe. Der Sprachumschalter wechselt zwischen Englisch und den angebotenen Übersetzungen. Bei einem Pflichtfeld muss der englische Ausgangswert vorhanden sein; weitere Übersetzungen bleiben optional. Bei der Anzeige verwendet OSIRIS die gewählte Sprache und fällt bei fehlender Übersetzung auf Englisch zurück.

| Bereich | Unterstützte Angaben |
| --- | --- |
| Projekte und Anträge | Kurzname, Titel und Zusammenfassung |
| Infrastrukturen | Name, Untertitel und Beschreibung |
| Personenprofile | Position, Forschungsprofil, Biografie, Ausbildung und Forschungsinteressen |
| Organisationseinheiten | Namen, Beschreibungen und Forschungsangaben |
| Konfigurierbare Formulare | Die jeweils angebotenen mehrsprachigen Standardmodule und [eigenen Textfelder](../custom_data/custom-fields.md) |

Direkt aufeinanderfolgende Sprachfelder im Builder teilen sich einen Umschalter. Ein anderes Feld oder ein Layout-Element dazwischen trennt sie in unabhängig umschaltbare Gruppen.

## Übernahme bisheriger Texte

Das Upgrade auf 3.0 migriert Personenprofile, Organisationseinheiten und das Positionsvokabular. Projekt-, Antrags- und Infrastrukturtexte werden mit den jeweiligen Formularmigrationen übernommen. Bisherige Ausgangstexte werden dabei als Englisch behandelt; deutsche Angaben bleiben als optionale Übersetzungen erhalten. Das ist eine Datenumstellung, keine automatische Übersetzung.

Für einen gesonderten oder wiederholten Durchlauf der Profil- und Einheitenmigration steht `/migrate/localization` bereit; vorhandene Sprachwerte bleiben erhalten. Eigene benutzerdefinierte Textfelder werden separat und ausdrücklich [konvertiert](../custom_data/custom-fields.md).
