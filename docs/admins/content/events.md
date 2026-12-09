---
tags:
    - Events
    - Formulare
---

# Event-Formulare konfigurieren

<!-- md:version 3.0.0 -->

OSIRIS 3.0 verwendet für Events den [gemeinsamen Formular-Builder](forms.md). Die Aktivierung der Funktion und die Rechte für Einladungen beschreibt die vorhandene Seite [Events verwalten](../further_infos/events.md). Die Bedienung für Nutzende erklärt die [Event-Anleitung](../../users/events.md).

## Gemeinsames Formular öffnen

Öffne **Administration → Datenmodell & Inhalte → Weitere Datenmodelle** (`/admin/data-model`) und wähle bei **Events** den Link **Im Formular-Builder bearbeiten** (`/admin/events/fields`). Eine Konfiguration gilt für **alle Veranstaltungstypen**.

Sie wird sowohl im regulären Event-Editor als auch beim Anlegen eines Events aus einer Aktivität verwendet. Auch die Detailansicht übernimmt die konfigurierte Feldauswahl, Beschriftung und Reihenfolge.

## Systemfelder und ergänzende Module

**Kurztitel, Veranstaltungstyp, Zeitraum und Ort** bleiben verpflichtende Systemfelder. Du kannst sie verschieben und beschriften, aber weder entfernen noch auf einzelne Rollen beschränken. Bei einem eintägigen Event kann das Enddatum leer bleiben; beim Speichern wird es auf das Startdatum gesetzt.

| Modul | Zweck |
| --- | --- |
| `event-title`, `event-type`, `date-range`, `location` | Die vier Systemmodule für Kurztitel, Typ, Zeitraum und Ort |
| `title_full`, `event-description` | Vollständiger Titel und formatierte Beschreibung |
| `country`, `url` | Land und Event-Webseite |
| `subtitle-loc` | Optionaler mehrsprachiger Untertitel; die bestehenden Titel- und Beschreibungsfelder bleiben einsprachig |
| `persons` oder `persons-role` | Zusätzliche Personenzuordnung, wahlweise mit Rollen; unabhängig von Teilnahme und Interesse |
| `topics`, `tags` | Forschungsbereiche und Schlagwörter, abhängig von aktivierten Funktionen und Rechten |
| `initiatives`, `objectives` | Verknüpfung mit Vorhaben und Zielen bei aktivierter Initiativen-Funktion; auch als Filter und Spalten in der erweiterten Event-Suche verfügbar |
| `event-public` | Freigabe für Portfolio bei aktivierter Portfolio-Funktion; bei neuen Events standardmäßig angekreuzt |

Veranstaltungstypen pflegst du über das [Vokabular](../custom_data/vocabulary.md) `event-type`. Weitere Angaben ergänzt du als [eigene Datenfelder](../custom_data/custom-fields.md), bei Textfeldern auch mehrsprachig.

!!! info "Teilnahme bleibt eine eigene Funktion"
    **Ich nehme teil** kann beim Anlegen eines Events die eigene Person direkt als teilnehmend eintragen. Der Shortcut erscheint nur bei neuen Events. Spätere Änderungen an Teilnahme oder Interesse erfolgen auf der Event-Detailseite; das Personenmodul ersetzt diese Funktionen nicht.

## Bestehende Events

Beim Upgrade wird der bisherige Formularaufbau als Standard übernommen. Bereits angepasste Formulardefinitionen behalten ihre Einstellungen; vorhandene Eventdaten und Speicherfelder bleiben erhalten.
