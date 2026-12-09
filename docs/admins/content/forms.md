---
tags:
    - Formulare
    - Datenmodell
    - Mehrsprachigkeit
---

# Gemeinsamer Formular-Builder

<!-- md:version 3.0.0 -->

[:simple-youtube: Zum Video](https://youtu.be/I1ZT2vlRFeA){.md-button}

Mit dem Formular-Builder legst du fest, welche Angaben Nutzende erfassen, in welcher Reihenfolge sie erscheinen und welche davon verpflichtend sind. OSIRIS 3.0 verwendet ihn für Aktivitäten, Projekte und Anträge sowie weitere Datenmodelle. Voraussetzung für die Konfiguration ist der Zugang zur Administration (`admin.see`).

!!! info "Video und Abbildungen"
    Das Video und die folgenden Abbildungen zeigen den Formular-Builder am Beispiel von Aktivitäten in einer früheren Oberfläche. Sie veranschaulichen weiterhin die Grundbedienung. Die verfügbaren Felder hängen vom Datenmodell ab; die Vorschau zeigt heute auch ungespeicherte Änderungen.

## Formular öffnen

| Inhalt | Einstieg in der Administration | Geltungsbereich |
| --- | --- | --- |
| [Aktivitäten](activities.md) | Datenmodell & Inhalte → Aktivitäten → Typ → Datenfelder bearbeiten | Ein Aktivitätstyp |
| [Projekte und Anträge](projects.md) | Datenmodell & Inhalte → Projekte → Projekttyp → Phase → Im Formular-Builder bearbeiten | Ein Projekttyp und eine Phase |
| [Events](events.md) | Datenmodell & Inhalte → Weitere Datenmodelle → Events | Alle Veranstaltungstypen gemeinsam |
| [Deadlines](deadlines.md) | Datenmodell & Inhalte → Weitere Datenmodelle → Deadlines | Alle Deadlines |
| [Infrastrukturen](infrastructures.md) | Datenmodell & Inhalte → Weitere Datenmodelle → Infrastrukturen | Alle Infrastruktur-Stammdaten |

Die weiteren Datenmodelle findest du unter `/admin/data-model`; dort wird auch das bereits dokumentierte [Initiativenformular](initiatives.md) verwaltet.

## Felder und Layout zusammenstellen

1. Suche links im Katalog nach einem Feld oder grenze die Auswahl über Themen ein. Das Fragezeichen öffnet Informationen und eine Vorschau zum Feld. [Benutzerdefinierte Felder](../custom_data/custom-fields.md) stehen in einem eigenen Abschnitt.
2. Ziehe das gewünschte Feld in den Formularbereich rechts. Der Katalog berücksichtigt den Inhaltstyp und bei Projekten die Phase.
3. Verschiebe Felder am Griff in die gewünschte Reihenfolge. Ergänze bei Bedarf **Überschrift**, **Absatz** für Hinweise oder **Trennlinie**.
4. Wähle ein Element aus, um seine Eigenschaften zu bearbeiten.
5. Prüfe den Entwurf über **Vorschau** und übernimm ihn mit **Speichern**.

Die Vorschau verwendet den aktuellen Entwurf; vorheriges Speichern ist dafür nicht nötig. Bei Projekten, Events, Deadlines und Infrastrukturen berücksichtigt auch die Detailansicht die Formularkonfiguration.

![Formular-Builder mit Feldkatalog und Formularbereich](screenshots/builder1.png)
///caption
Links wählst du Felder und Layout-Elemente aus; rechts stellst du das Formular zusammen.
///

### Beispiel: Ein Formular gliedern

Mit Überschriften, Absätzen und Trennlinien kannst du zusammengehörige Angaben in Abschnitte gliedern. Im Beispiel werden Angaben zu einem Poster und einem Vortrag getrennt dargestellt.

=== "Formularaufbau"

    ![Formular mit Abschnitten für Poster und Vortrag](screenshots/builder_poster_erweitert.png)
    ///caption
    Layout-Elemente gliedern das Formular; schmalere Felder stehen nebeneinander.
    ///

=== "Vorschau"

    ![Vorschau des gegliederten Aktivitätsformulars](screenshots/builder_poster_erweitert_vorschau.png)
    ///caption
    Die Vorschau zeigt die Eingabefelder und ihre Gliederung. Der im älteren Screenshot sichtbare Hinweis zum vorherigen Speichern gilt nicht mehr.
    ///

## Eigenschaften und Systemfelder

Je nach Feld kannst du die Beschriftung überschreiben, einen Hilfetext hinterlegen, die Breite ändern und **Pflichtfeld**, **empfohlenes Feld** oder eine Rollenbeschränkung einstellen. Ein empfohlenes Feld weist auf eine erwünschte Angabe hin, verhindert aber kein Speichern ohne Wert. Beschriftungen, Hilfetexte und Layouttexte lassen sich im Builder auf Englisch und Deutsch pflegen.

Ein Schloss kennzeichnet ein **Systemfeld**. Es kann verschoben, aber nicht entfernt oder für einzelne Rollen ausgeblendet werden. Systemseitig benötigte Pflichtangaben lassen sich nicht zu optionalen oder empfohlenen Angaben machen. Welche Systemfelder gelten, erklärt die jeweilige Inhaltsseite.

!!! tip "Pflichtangaben gezielt einsetzen"
    Beschränke Pflichtfelder auf Angaben, die bei der Erfassung zuverlässig vorliegen. Verwende Hilfetexte für Erwartungen an Inhalt oder Format und prüfe das Ergebnis in der Vorschau.

### Beispiel: Einen Hilfetext ergänzen

Wähle ein Feld aus und hinterlege unter seinen Eigenschaften einen Hilfetext. Er unterstützt Nutzende bei der Eingabe, beispielsweise mit einer Erläuterung zur gewünschten Ortsangabe.

=== "Eigenschaften"

    ![Eigenschaften des Ortsfeldes mit Beschriftungen, Hilfetexten und Breite](screenshots/builder_help_location.png)
    ///caption
    Beschriftungen und Hilfetexte lassen sich auf Englisch und Deutsch pflegen.
    ///

=== "Anzeige im Formular"

    ![Hilfetext beim Ausfüllen des Ortsfeldes](screenshots/builder_help_location_vorschau.png)
    ///caption
    Der hinterlegte Hilfetext wird bei der Eingabe am Feld angezeigt.
    ///

## Mehrsprachige Felder

Wähle die mehrsprachige Variante eines Textmoduls, wenn ein Wert in mehreren Sprachen gepflegt werden soll. Die [Sprachverwaltung](../settings/languages.md) bestimmt die angebotenen Inhaltssprachen. Englisch ist die Ausgangssprache; Pflichtangaben gelten nur für Englisch, weitere Übersetzungen sind optional.

| Modul | Zweck und Verfügbarkeit |
| --- | --- |
| `title-loc` | Mehrsprachiger Titel für Aktivitäten, Projekte und Anträge sowie Initiativen |
| `name-loc` | Mehrsprachiger Name für Aktivitäten, Projekte und Anträge, Infrastrukturen sowie Initiativen |
| `subtitle-loc` | Mehrsprachiger Untertitel, zusätzlich auch für Events verfügbar |
| `abstract-loc` | Mehrsprachige Zusammenfassung für Aktivitäten, Projekte und Anträge |
| `description-loc` | Mehrsprachige formatierte Beschreibung für Aktivitäten, Projekte und Anträge, Infrastrukturen sowie Initiativen |

Die IDs helfen beim Wiederfinden im Katalog. Verwende jeweils die einfache **oder** die mehrsprachige Variante desselben Feldes: Beide speichern dieselbe Angabe und können nicht gemeinsam im Formular stehen.

=== "Gemeinsamer Sprachumschalter"

    Ordne Sprachfelder direkt hintereinander an, beispielsweise Name, Titel und Beschreibung. Auch mehrsprachige eigene Textfelder können dazugehören. Die Gruppe erhält einen gemeinsamen Sprachumschalter.

=== "Getrennte Sprachumschalter"

    Ein anderes Feld oder ein Layout-Element zwischen den Sprachfeldern trennt die Gruppe. Damit lassen sich Abschnitte unabhängig voneinander übersetzen.

## Personen und Verknüpfungen

| Modul | Einsatz |
| --- | --- |
| `persons` | Personen ohne zusätzliche Rollenauswahl; für Aktivitäten, Events und Deadlines sowie Initiativen |
| `persons-role` | Alternative Personendarstellung mit Rollen aus dem Vokabular `persons-role`, etwa Mitglied, Leitung oder Co-Leitung |
| `persons-project` | Projektpersonen mit Projektrolle und Organisationseinheiten; Einzelheiten zu Mitgliedschaftszeiträumen unter [Projekte](projects.md) |
| `website` | Allgemeiner Weblink für Aktivitäten, Projekte und Anträge sowie Initiativen; Events und Deadlines verwenden `url` |
| `initiatives` | Direkte Zuordnung zu einem oder mehreren gemeinsamen Vorhaben |
| `objectives` | Zuordnung zu Zielen; die zugehörigen Initiativen werden automatisch mitgespeichert |

`persons` und `persons-role` sind alternative Ansichten derselben Personenzuordnung und dürfen nicht gemeinsam im Formular stehen. Die Infrastruktur-Personenverwaltung bleibt separat.

Die Verknüpfungsmodule `initiatives` und `objectives` stehen für Aktivitäten, Projekte und Anträge, Events, Deadlines und Infrastrukturen bereit. Sie benötigen die aktivierte Initiativen-Funktion. Auswahl und Berechtigungen erklärt die vorhandene [Initiativen-Dokumentation](initiatives.md).
