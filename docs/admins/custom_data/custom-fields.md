---
status: false
tags:
    - Benutzerdefinierte Felder

---

# Benutzerdefinierte Felder

[:simple-youtube: Zum Video](https://youtu.be/FxK_zLE9Cso){.md-button}

Auf dieser Seite kannst du in OSIRIS Felder hinzufügen, die dir bei der Beschreibung einer Aktivität, eines Projekts oder auch bei den Personendaten fehlen. In konfigurierbaren Formularen ergänzt du diese Felder über den [Formular-Builder](../content/forms.md).

![custom fields](screenshots/custom_fields.png)
///caption
Beispiel für benutzerdefinierte Felder
///

Bei dem Erstellen eines neuen Feldes musst du zunächst eine ID für das Feld wählen, welche im Gegensatz zum Rest nicht mehr geändert werden kann. Hier ist es wichtig, das du einen einzigartigen und eindeutigen Namen wählst, der **keine Leerzeichen oder Punkte** beinhaltet. Der Name, den du für dein Feld wählst, wird in der Vorlage als Überschrift für das Feld genutzt.
Für das Feld kannst du eine der hier aufgelisteten Formate wählen:

- **Textfelder**: *Normaler Text* eignet sich für kurze Angaben, *Langer Text* für längere Texte und *Text mit Formatierung* für formatierte Beschreibungen. Alle drei Formate unterstützen auch mehrsprachige Inhalte.

- **Zahlenfelder**: Wählst du das Format *Integer*, wird ein Feld für ganze Zahlen erstellt. Mit *Float* kann eine Dezimalzahl eingetragen werden.

- **Liste**: Mit der Option *List* kannst du eine Liste an Optionen erstellen, die bei der Erstellung einer Aktivität ausgewählt werden können. Du kannst hier auch einstellen, ob eine Mehrfachauswahl möglich ist oder nicht.

- **Date**: Hiermit kannst du ein Datumsfeld erstellen - das Datum kann dann im Formular über eine Kalender-Funktion eingefügt werden.

- **Boolean**: Über die Boolean-Formatierung kannst du zwei verschiedene Datenfelder einfügen: Eine *Checkbox* oder die Option zwischen *ja/nein* zu wählen.

- **URL**: Über das URL-Feld können Nutzende bei dem Erstellen einer Aktivität eine Website hinterlegen.

![custom fields layout](screenshots/custom_fields_layout.png)
///caption
So sehen die Custom Fields aus, wenn sie einer Aktivität hinzugefügt wurden. Du siehst, dass der gewählte Name oben als Bezeichnung für das Feld verwendet wird.
///

![custom fields liste](screenshots/custom_fields_liste.png)
///caption
Nutzende können in der Liste per Dropdown eine Mehrfachauswahl treffen, wenn dies von dir zugelassen wurde.
///

Im [Formular-Builder](../content/forms.md) findest du deine eigenen Felder zusammen mit den verfügbaren Standardmodulen. Füge sie jedem gewünschten Formular hinzu und lege dort Reihenfolge und Pflichtangaben fest. Bei Projekten und Anträgen konfigurierst du jede Phase separat; auch Events, Deadlines und Infrastrukturen unterstützen eigene Felder.

## Mehrsprachige Textfelder

<!-- md:version 3.0.0 -->

Für **Normaler Text**, **Langer Text** und **Text mit Formatierung** kannst du mehrsprachige Werte verwenden. Die Eingabe erhält einen Sprachumschalter für die in der [Sprachverwaltung](../settings/languages.md) angebotenen Sprachen. Englische und deutsche Feldnamen beschriften das Feld; die Mehrsprachigkeit betrifft dagegen die eingegebenen Inhalte.

=== "Neues Feld"

    Wähle beim Anlegen eines der drei Textformate und aktiviere **Mehrsprachiges Feld**. Speichere das Feld und ergänze es in den benötigten Formularen.

=== "Bestehendes Feld"

    Öffne das gespeicherte Textfeld und wähle **In mehrsprachiges Feld konvertieren**. Prüfe den Hinweis und bestätige mit **Dauerhaft konvertieren**. Vorhandene Texte werden überall, wo dieses Feld verwendet wird, als englische Ausgangswerte erhalten. Andere offene Änderungen auf der Seite werden dabei nicht gespeichert; die Konvertierung verwendet die bereits gespeicherte Feldkonfiguration.

!!! warning "Dauerhafte Umstellung"
    Die Mehrsprachigkeit kann nicht rückgängig gemacht werden. Danach ist auch das Feldformat festgelegt. Normales Speichern einer bestehenden Feldkonfiguration löst keine Konvertierung und keine Datenmigration aus.

Bei Pflichtfeldern ist nur der englische Wert erforderlich; weitere Übersetzungen sind optional. Die Anzeige folgt der Oberflächensprache und fällt bei fehlender Übersetzung auf Englisch zurück. Bestehende Filter, gespeicherte Suchen und die Sortierung verwenden weiterhin den englischen Wert.

Im Builder können direkt aufeinanderfolgende mehrsprachige Standardmodule und eigene Textfelder einen gemeinsamen Sprachumschalter erhalten. Ein anderes Feld oder ein Layout-Element trennt die Gruppe.
