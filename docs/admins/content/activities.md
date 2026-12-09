---
status: false
tags:
- Aktivitäten
---

# Aktivitäten verwalten

[:simple-youtube: Zum Video](https://youtu.be/PDmlmwsR3eI){.md-button}

Die Aktivitäten in OSIRIS sollen im besten Fall alles abdecken, womit sich Forschende in eurer Einrichtung befassen. Die **Kategorien** helfen dabei, die Aktivitäten sinnvoll einzuteilen und mit Überbegriffen wie *Publikationen*, *Vorträge* oder *Lehre* zu versehen. Innerhalb einer Kategorie können individuelle **Typen** erstellt werden, die dann die Vorlage einer Aktivität abbilden. Hierunter fallen zum Beispiel *Journal Article*, *Buchkapitel* oder *Preprint*.
Standardmäßig findest du in OSIRIS folgende Kategorien mit ihren Typen:

- Publikationen
??? example "Typen von Publikationen"
    - Journal Article
    - Non-refereed
    - Buch
    - Buchkapitel
    - Preprint
    - Abschlussarbeit
    - Weitere Publikationen

- Vorträge
??? example "Typen von Vorträgen"
    - Vortrag

- Reviews & Editorials
??? example "Typen von Reviews & Editorials"
    - Peer-Review
    - Editorenschaft
    - Review einer Abschlussarbeit
    - Sonstiges Review

- Poster
??? example "Typen von Postern"
    - Poster

- Studierende & Gäste
??? example "Typen von Studierende & Gäste"
    - Studenten
    - Abschlussarbeiten
    - Gäste

- Lehre
??? example "Typen von Lehre"
    - Lehre

- Software & Daten
??? example "Typen von Software & Daten"
    - Software & Daten

- Awards
??? example "Typen von Awards"
    - Award


Die Kategorien sind mit einer Farbe markiert, die sich auch in der Auflistung der Typen widerspiegelt. Du kannst die bestehenden Kategorien und Typen bearbeiten: Unter anderem Farbe und Icons können gewechselt, IDs, Namen und Beschreibungen geändert sowie Datenfelder angepasst werden. Du kannst auch neue Kategorien erstellen und Typen zu bestehenden oder neuen Kategorien hinzufügen.

## Neue Kategorie erstellen

Unter Datenmodell & Inhalte &#8594 Aktivitäten kannst du eine neue Kategorie hinzufügen.

![Kategorie hinzufügen](screenshots/kategorie_erstellen.png)
///caption
Seite, um eine neue Kategorie zu erstellen
///

Zunächst musst du eine einzigartige ID wählen. Mit einem Klick auf *muss einzigartig sein* siehst du eine Liste aller vergebenen IDs. Mit einem Klick auf *Icon* kannst du dir ein passendes Icon für deine neue Kategorie aussuchen, indem du den entsprechenden Text einfach in das Feld kopierst.
Du kannst auf dieser Seite auch einstellen, welche Rollen in OSIRIS die eingetragenen Aktivitäten, die in diese Kategorie fallen, sehen können. Dies ist zum Beispiel nützlich für vertrauliche Einträge. Jeder Nutzende kann für diese Kategorie Einträge generieren und die eigenen sehen, die Einträge anderer Nutzender in dieser Kategorie aber nicht. Werden in eurem Institut beispielsweise Patente in OSIRIS eingetragen, soll vielleicht jede Person in der Lage sein ein Patent einzutragen und dies auch weiterhin im eigenen Verlauf zu sehen, andere Patent-Einträge werden aber nicht angezeigt.

<!-- md:version 1.6.0 -->

Falls du für die Aktivitätstypen in dieser Kategorie einen Workflow erstellt hast, kannst du diesen hier auswählen. Damit wird der Workflow auf alle Aktivitäten in dieser Kategorie angewendet.


## Neuen Typen erstellen

Du kannst Kategorien neue Typen hinzufügen. Auch hier brauchst du eine einzigartige ID und kannst dir ein Icon aussuchen. Die Farbe des Typen passt sich an die Kategorie an. Diese kannst du auch noch spontan während des Erstellens des neuen Typen ändern. Die von dir gewählte Beschreibung wird den Nutzenden beim Erstellen von diesem Typen Aktivität als Infokästchen angezeigt und sollte beschreiben, für welche Einträge diese Vorlage geeignet ist.

![Typ erstellen](screenshots/typen_erstellen.png)
///caption
Seite, um einen neuen Typ Aktivität zu erstellen
///
---
![Typen erstellen Infofeld](screenshots/typen_erstellen_infofeld.png)
///caption
So wird die von dir gewählte Beschreibung dann in der Vorlage der Aktivität aus
///


Sei dir bewusst, dass bei der Wahl *Diese Art von Aktivität sollte in OSIRIS Portfolio sichtbar sein* alle unter diesem Typen eingetragenen Aktivitäten über die Website nach außen hin sichtbar sind. Nachdem du gespeichert hast, sollte dein neu erstellter Typ von Aktivität in der Auflistung der Kategorie erscheinen und steht jedem Nutzenden für einen entsprechenden Eintrag zur Verfügung.

![Beispiel](screenshots/neue_typen_beispiel.png)
///caption
Die neu erstellte Kategorie **ehrenamtliche Engagements** mit den neu erstellten Typen **Betriebsrat** und **Beruf und Familie**.
///


## Aktivitätstyp kopieren

<!-- md:version 3.0.0 -->

Öffne einen vorhandenen Aktivitätstyp in der Administration und wähle **Kopieren**. OSIRIS füllt das Formular mit dessen Konfiguration einschließlich der Formularfelder vor. Vergib eine neue eindeutige ID, passe Namen und abweichende Einstellungen an und speichere den neuen Typ. Damit kannst du ähnliche Typen anlegen, ohne ihr Formular erneut zusammenzustellen.

## Formular-Builder

<!-- md:version 3.0.0 -->

Öffne bei einem gespeicherten Aktivitätstyp neben **Datenfelder** den Link **Bearbeiten**. Im [gemeinsamen Formular-Builder](forms.md) stellst du Felder und Layout zusammen, änderst ihre Reihenfolge und legst Beschriftungen, Hilfetexte und Pflichtangaben fest. Die Vorschau zeigt den aktuellen Entwurf auch vor dem Speichern. Mit **Speichern** übernimmst du die Änderungen für diesen Aktivitätstyp.

![Datenfelder eines Aktivitätstyps bearbeiten](screenshots/Datenfelder.png)
///caption
Über **Bearbeiten** bei den Datenfeldern öffnest du den Formular-Builder für diesen Aktivitätstyp.
///

Die [gemeinsame Anleitung mit Video und Beispielen](forms.md) erklärt die Bedienung, Systemfeld-Regeln und mehrsprachigen Varianten. Der Katalog zeigt nur Module, die für Aktivitäten verfügbar sind; [eigene Datenfelder](../custom_data/custom-fields.md) stehen dort ebenfalls bereit.

### Formular eines anderen Aktivitätstyps übernehmen

Über **Formular laden** kannst du ein vorhandenes Aktivitätsformular als Ausgangspunkt verwenden und anschließend anpassen.

!!! warning "Vorlage ersetzt den Entwurf"
    Das Laden ersetzt den aktuellen Formularentwurf. Dauerhaft übernommen wird er erst mit **Speichern**.

### Nützliche Module für Aktivitäten

| Modul | Einsatz |
| --- | --- |
| `title-loc`, `abstract-loc`, `description-loc` | Titel, Zusammenfassung oder Beschreibung mit optionalen Übersetzungen. Verwende jeweils die einfache oder die mehrsprachige Variante. |
| `name`, `name-loc`, `subtitle-loc` | Zusätzlicher Name oder mehrsprachiger Untertitel, wenn der Aktivitätstyp diese Angaben benötigt. |
| `website` | Allgemeiner Weblink zur Aktivität. |
| `persons`, `persons-role` | Personenzuordnung unabhängig von bibliografischen Autorenpositionen; alternativ mit Rollen aus dem Vokabular `persons-role`. Verknüpfte OSIRIS-Personen werden auch der Aktivität zugeordnet. Verwende nur eine der beiden Varianten. |
| `initiatives`, `objectives` | Zuordnung zu gemeinsamen Vorhaben oder deren Zielen. Voraussetzung ist die aktivierte Funktion; Details zur Auswahl erklärt die [Initiativen-Dokumentation](initiatives.md). |

Für Publikationen bleiben die bibliografischen Autorenfelder passend. Personenmodule ergänzen andere Zuordnungen, beispielsweise Beteiligte an einer Veranstaltung. Ordne mehrsprachige Felder direkt hintereinander an, wenn sie einen gemeinsamen Sprachumschalter erhalten sollen.
