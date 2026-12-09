---
tags:
    - Infrastrukturen
    - Formulare
    - Mehrsprachigkeit
    - KDSF
---

# Infrastrukturen

<!-- md:feature -->

Forschungsinfrastrukturen werden in OSIRIS als eigene Inhalte erfasst. Aktiviere sie unter **Administration → Einstellungen → Funktionen → Forschungsinfrastrukturen**. Die Bezeichnung des Bereichs passt du über die [Sprachverwaltung](../settings/languages.md) an.

## Stammdatenformular konfigurieren

<!-- md:version 3.0.0 -->

Öffne **Administration → Datenmodell & Inhalte → Weitere Datenmodelle** (`/admin/data-model`). Wähle im Abschnitt **Infrastrukturen** den Link **Im Formular-Builder bearbeiten** (`/admin/infrastructures/fields`). Die gemeinsame Konfiguration gilt für die Stammdaten aller Infrastrukturen.

Im [Formular-Builder](forms.md) kannst du Felder anordnen, beschriften, als Pflicht- oder Kann-Felder einstellen und durch Überschriften, Hinweise und Trennlinien gliedern. [Eigene Datenfelder](../custom_data/custom-fields.md) stehen ebenfalls im Katalog bereit. Die Detailansicht berücksichtigt die konfigurierte Auswahl und Reihenfolge.

**ID, Name und Laufzeit sind Systemfelder.** Sie bleiben sichtbar und verpflichtend, können aber verschoben werden. Die ID ist nach dem Anlegen unveränderlich. Der Beginn ist erforderlich; ein leeres Ende steht für eine offene Laufzeit.

## Nützliche Module

| Modul | Zweck |
| --- | --- |
| `name-loc` | Mehrsprachiger Name, als Systemfeld erforderlich. |
| `subtitle-loc`, `description-loc` | Mehrsprachiger Untertitel und formatierte Beschreibung. Direkt aufeinanderfolgende Sprachfelder teilen sich einen Umschalter. |
| `infrastructure-category`, `infrastructure-type`, `infrastructure-access` | Kategorie, Typ und Zugang; Auswahlwerte werden über die gleichnamigen [Vokabulare](../custom_data/vocabulary.md) gepflegt. |
| `infrastructure-link`, `contact-email` | Webseite und Kontaktadresse. |
| `infrastructure-collaborative` | Verbundinfrastruktur einschließlich Partnern und Koordinator. |
| `topics` | Forschungsbereiche bei aktivierter Funktion. |
| `initiatives`, `objectives` | Zuordnung zu gemeinsamen Vorhaben und Zielen bei aktivierter Initiativen-Funktion. |

Pflichtangaben in Sprachfeldern beziehen sich auf Englisch; weitere Übersetzungen sind optional. Bei fehlender Übersetzung zeigt OSIRIS den englischen Wert. Die [Sprachverwaltung](../settings/languages.md) legt die angebotenen Sprachen fest.

## Personen und Statistik

Die **Personenverwaltung** bleibt ein separater Bereich und wird nicht über das Stammdatenformular konfiguriert. Auch **Statistikfrequenz und Statistikfelder** bleiben eigene Einstellungen. Zusätzliche Statistikfelder pflegst du über das Vokabular `infrastructure-stats`.

## Übernahme bestehender Daten

Beim Upgrade auf 3.0 wird die bisherige Feldauswahl einschließlich eigener Datenfelder übernommen. Neue Installationen erhalten ein Standardformular. Namen, Untertitel und Beschreibungen werden als Sprachfelder gespeichert: Bisherige Texte werden nach Englisch übernommen, deutsche Angaben bleiben als optionale Übersetzungen erhalten.

Die KDSF-Zuordnungen bleiben als technisches Mapping bestehen; die bisherigen KDSF-Kennzeichnungen in der Infrastruktur-Oberfläche entfallen.
