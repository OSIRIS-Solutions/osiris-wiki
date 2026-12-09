---
status: false
tags:
    - Projekte
---
<!-- md:version 1.2.2 -->
<!-- md:feature -->

# Projekte verwalten

Mit der **Projekt**-Funktion bietet OSIRIS die Möglichkeit, jeden Schritt eines beantragten Projektes am Institut im Auge zu behalten und zu verwalten. Auf dieser Seite werden die Einstellungen erklärt, die du bezüglich der Projekt-Funktion im Admin-Bereich vornehmen kannst. Erklärungen zur Anwendung findest du [hier](/users/projects/).

Projekte sind eine optionale Funktion und müssen im Admin-Bereich unter **Einstellungen &#8594 Funktionen** eingeschaltet werden. Folgend erscheint der Button *Projekte* im Menü links unter *Daten*.

Unter **Inhalte &#8594 Projekte** können verschiedene Kategorien von Projekten angelegt und bestehende bearbeitet werden.

## Erstellen einer neuen Projekt-Kategorie

Im Admin-Bereich ist es dir möglich, verschiedene Kategorien von Projekten anzulegen. Dies kann besonders nützlich sein, wenn es an eurem Institut neben Drittmittel-Projekten noch andere Arten von Projekten gibt, die ihr mit OSIRIS erfassen möchtet.

![Neues Projekt](screenshots/projekt_neu.png)
///caption
Button, um eine neue Projekt-Kategorie anzulegen
///

Wie bei [Aktivitäts-Kategorien](/admins/content/activities/#neue-kategorie-erstellen) musst du auch hier folgende Angaben machen:

- **einzigartige ID:** Wähle eine ID für deine Projekt-Kategorie, die einzigartig ist
- **Icon:** Über den Link gelangst du zu einer Seite, auf der du dir ein passendes Icon zu deiner Kategorie aussuchen kannst. Du musst nur den Code in das Feld kopieren
- **Farbe:** Wähle eine Farbe für deine Kategorie
- **Name:** Gebe deiner Projekt-Kategorie einen eindeutigen und kurzen Namen

Neben den Pflichtangaben kannst du für deine neue Kategorie noch viele verschiedene Einstellungen vornehmen.

![Projekt erstellen](screenshots/projekte_ertsellen.png)
///caption
Hier hast du die Möglichkeit verschiedene Einstellungen für deine neue Projekt-Kategorie vorzunehmen
///

- **Deaktivieren:** Du hast die Option, diese Projekt-Kategorie zu deaktivieren. Deaktivierte Projekt-Kategorien bleiben für vorhandene Projekte erhalten, es können aber keine neuen hinzugefügt werden.
- **Teilprojekte:** Hier kannst du bestimmen, ob Nutzende Teilprojekte zu dieser Kategorie von Projekten hinzufügen dürfen. Teilprojekte sind Projekte, die mit einem Hauptprojekt verknüpft sind und in der Projektübersicht angezeigt werden.
- **Anträge:** Ein Projekt kann entweder direkt angelegt werden oder durchläuft zuerst eine Antragsphase. Je nach Art des Projekts ist es sinnvoll, neue Projekte nur als Antrag aufzunehmen oder die Anträge komplett wegzulassen. Der Button *Anträge* erscheint bei Auswahl links im Menü direkt über dem *Projekt* Button.
- **Benachrichtigungen:** Hier kannst du einstellen welche Rolle von Nutzenden oder welche individuellen Nutzenden beim Erstellen eines neuen Projekts bzw. Antrags oder bei Änderungen informiert werden müssen. Um dies via E-Mail zu machen, müssen die [E-Mail Einstellungen](/admins/email/) korrekt eingerichtet und funktionsfähig sein.

## Formulare je Projekttyp und Phase

<!-- md:version 3.0.0 -->

Nach dem Speichern der allgemeinen Einstellungen öffnet sich die Phasenübersicht des Projekttyps. Wähle bei der gewünschten Phase **Im Formular-Builder bearbeiten**. Jede Phase besitzt ein eigenes Formular; Änderungen gelten nur für diesen Projekttyp und diese Phase. Die gemeinsame [Anleitung zum Formular-Builder](forms.md) erklärt Feldauswahl, Gliederung, Eigenschaften und Vorschau.

=== "Mit Anträgen"

    Konfiguriere **Beantragt**, **Bewilligt**, **Abgelehnt** und **Projekt** passend zum Verfahren. Der Katalog bietet nur die für die jeweilige Phase verfügbaren Module und zusätzlich [eigene Datenfelder](../custom_data/custom-fields.md).

=== "Direkt als Projekt"

    Konfiguriere die Phase **Projekt** für die direkte Erfassung. Antragsphasen werden bei diesem Verfahren nicht angeboten.

!!! info "Entwurfsphase ist vorbereitet"
    Die zusätzlich angezeigte Phase **Entwurf** (`draft`) bereitet einen späteren internen Freigabeprozess vor. Sie steht in OSIRIS 3.0 noch nicht für die Erfassung zur Verfügung. Neue Anträge starten weiterhin als **Beantragt**.

### Systemfelder

Die folgenden Angaben bleiben als Pflichtfelder erhalten. Du kannst sie verschieben und beschriften, aber weder entfernen noch auf einzelne Rollen beschränken.

| Phase | Systemfelder |
| --- | --- |
| Beantragt | Kurzname, Titel, Einreichungsdatum, beantragte Laufzeit, Fördererkategorie, Projektpersonen |
| Bewilligt | Kurzname, Titel, Bewilligungsdatum, bewilligte Laufzeit, Projektpersonen |
| Abgelehnt | Ablehnungsdatum; keine erneute Personenzuordnung |
| Projekt | Kurzname, Titel, Projektlaufzeit, Fördererkategorie, Projektpersonen |
| Entwurf (vorbereitet) | Kurzname, Projektpersonen |

Die Detailansichten übernehmen ebenfalls Feldreihenfolge, Beschriftungen und Gliederung der jeweiligen Konfiguration.

### Mehrsprachige Angaben und Personen

Für **Kurznamen, Titel und Zusammenfassungen** stehen `name-loc`, `title-loc` und `abstract-loc` bereit. Pflichtangaben beziehen sich auf Englisch, weitere Übersetzungen sind optional. Direkt aufeinanderfolgende Sprachfelder erhalten einen gemeinsamen Umschalter. Mehr dazu unter [Sprachen und mehrsprachige Inhalte](../settings/languages.md).

Das Modul **Projektpersonen** (`persons-project`) bündelt Personen, Projektrollen und Organisationseinheiten. Rollen werden über `project-person-role` gepflegt. Bei Projekten gilt zunächst die gesamte Laufzeit; über das Uhr-Symbol können abweichende Mitgliedschaftszeiträume erfasst werden. Bei Anträgen werden diese Datumsfelder nicht angezeigt.

### Modulkatalog für Projektformulare

| Bereich | Module und Zweck |
| --- | --- |
| Stammdaten | `acronym` (Akronym), `internal_number` (interne ID), `purpose` (Zweck), `project_type` (Projektart), `comment` (Kommentar), `website` (Weblink), `description` / `description-loc` (Beschreibung) |
| Verfahren und Laufzeit | `submission_date`, `approval_date`, `rejection_date` für Verfahrensdaten; `project-date-proposed` für beantragte und `project-date` für bewilligte bzw. tatsächliche Laufzeit |
| Förderung | `funder` (Fördererkategorie), `funding_organization`, `funding_program` / `funding_program_select` (Freitext bzw. Auswahl), `funding_number` (Förderkennzeichen); `scholarship` und `university` für Stipendien und Universitätsauswahl |
| Fördersummen | `grant_sum_proposed`, `grant_income_proposed`, `grant_subproject_proposed` für beantragte Summen; `grant_sum`, `grant_income`, `grant_subproject` für bewilligte Summen des Gesamtprojekts, des Instituts und von Teilprojekten |
| Zusammenarbeit | `institute-role` (Rolle des Instituts, Vokabular `project-institute-role`), `joint_project` (Verbundprojekt), `coordinator` (Koordinator-Einrichtung) |
| Fachliche Zuordnung | `research-countries`, `topics`, `kdsf-ffk` für Länder, Forschungsbereiche und KDSF-Forschungsfelder; `initiatives` und `objectives` bei aktivierter Initiativen-Funktion |
| Planung | `personnel` (Personalmaßnahmen), `in-kind` (eigener Personaleinsatz), `ressources` (zusätzliche Ressourcen) in frühen Phasen |
| Präsentation und weitere Funktionen | `image` und `public` für Projektbild und öffentliche Freigabe in der Projektphase; `nagoya` für Nagoya-Relevanz und betroffene Länder bei aktivierter Funktion |

### Bestehende Konfigurationen

Beim Upgrade werden Abschnitte, Feldreihenfolge und Pflichtangaben übernommen. Ein vorhandenes Kommentarfeld wird ans Ende gesetzt und kann danach frei verschoben werden. Die bisherige Konfiguration bleibt während der Umstellung zusätzlich erhalten. Vorhandene Kurznamen, Titel und Zusammenfassungen werden als englische Ausgangswerte übernommen; deutsche Angaben bleiben als optionale Übersetzungen erhalten.

## Vokabular

Viele der vorgegebenen Felder findest du in den auszufüllenden Formularen als Dropdown-Auswahl wieder. Um die Auswahl zu bearbeiten, kannst du das [Vokabular](../custom_data/vocabulary.md) für das jeweilige Feld anpassen. Die Standard-Werte entsprechen oft dem KDSF-Vokabular und sollten nicht geändert werden.

:exclamation: Aus technischen Gründen ist es nicht möglich Werte zu löschen. Du kannst sie aber inaktivieren, damit sie nicht mehr im Dropdown angezeigt werden.

## Nutzer-Rechte

Für **Projekte und Anträge** gibt es eine Vielzahl von Rechten, die du individuell an Nutzerrollen vergeben kannst. Dabei wird zwischen Rechten für Anträge und Projekte, sowie für eigens erstellte Einträge oder alle vorhandenen Einträge unterschieden.

![Projekte Rechte](screenshots/projekte_rechte.png)
///caption
Übersicht über die Rechte für Projekte und Anträge, die du den individuellen Nutzerrollen in OSIRIS zuteilen kannst
///

Hier solltest du vor allem darauf achten, die Rechte zum **löschen** nur an ausgewählte Rollen zu vergeben. Zudem sollte abgestimmt werden, ob alle Nutzenden einen Überblick über alle laufenden Anträge und Projekte haben sollten oder ob die Sicht der Einträge beschränkt werden soll.

### Frühere Antragsphasen korrigieren

<!-- md:version 3.0.0 -->

Das zusätzliche Recht **Frühere Antragsphasen korrigieren** (`proposals.edit-past-phases`) erlaubt Korrekturen bereits durchlaufener Phasen. Das normale Bearbeitungsrecht für den Antrag bleibt erforderlich. Die Korrektur löst keinen Statuswechsel aus; aktueller Status und bewilligte Laufzeit bleiben bei der Korrektur beantragter Angaben erhalten. Die bearbeitete Phase wird in der Historie vermerkt. Gemeinsam verwendete Angaben wie Titel und Personen gelten weiterhin für den gesamten Antrag.
