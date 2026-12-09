---
tags:
    - Deadlines
    - Formulare
---

# Deadline-Formulare konfigurieren

<!-- md:version 3.0.0 -->

Deadlines erinnern an Termine, beispielsweise für Ausschreibungen oder interne Abgaben. In OSIRIS 3.0 stellst du das Erfassungsformular mit dem [gemeinsamen Formular-Builder](forms.md) zusammen.

## Formular öffnen und anpassen

Öffne **Administration → Datenmodell & Inhalte → Weitere Datenmodelle** (`/admin/data-model`) und wähle bei **Deadlines** den Link **Im Formular-Builder bearbeiten** (`/admin/deadlines/fields`). Die gemeinsame Konfiguration gilt für alle Deadlines. Editor und Detailansicht übernehmen Feldauswahl, Beschriftungen, Gliederung und Reihenfolge.

**Titel, Termin und Typ** bleiben verpflichtende Systemfelder. Sie können verschoben und beschriftet, aber weder entfernt noch auf einzelne Rollen beschränkt werden.

| Modul | Zweck |
| --- | --- |
| `deadline-title`, `deadline-date`, `deadline-type` | Systemmodule für Titel, Datum und Typ |
| `deadline-description`, `url` | Formatierte Beschreibung und weiterführender Link |
| `persons` oder `persons-role` | Zugeordnete Personen, wahlweise mit Rollen aus `persons-role` |
| `initiatives`, `objectives` | Zuordnung zu Vorhaben und Zielen bei aktivierter Initiativen-Funktion |

Die Typen pflegst du über das [Vokabular](../custom_data/vocabulary.md) `deadline-type`. Zusätzliche Angaben ergänzt du als [eigene Datenfelder](../custom_data/custom-fields.md). Für mehrsprachige Texte stehen eigene Textfelder zur Verfügung; die Standardfelder für Titel und Beschreibung bleiben einsprachig.

## Zielgruppen und Fristanzeige

Die Auswahl der **Zielgruppen-Rollen** bleibt im Deadline-Editor außerhalb des Builders erhalten. Sie bestimmt, welchen Rollen die Deadline angezeigt wird. Ohne Auswahl verwendet OSIRIS die Rolle `user`, die jeder angemeldeten Person automatisch zugewiesen wird. Damit ist die Deadline für alle relevant. Eine Personenzuordnung über ein Formularmodul ersetzt diese Zielgruppenauswahl nicht.

Die Detailansicht zeigt weiterhin den Friststatus, etwa heute, verbleibende Tage oder bereits abgelaufen. Für noch nicht abgelaufene Deadlines steht **Zum Kalender hinzufügen** zur Verfügung.

## Bestehende Deadlines

Beim Upgrade wird das bisherige Formular als Standarddefinition übernommen. Vorhandene Deadlines und bereits angepasste Formulardefinitionen bleiben erhalten.
