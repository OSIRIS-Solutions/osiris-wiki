---
tags:
- Events
---

# Events in OSIRIS

OSIRIS kann zur zentralen Verwaltung von anstehenden Konferenzen, Kongressen oder sonstigen Events genutzt werden. Events sind eine Funktion, die von der Administration aktiviert werden muss. Falls du keinen Reiter für Events links im Menü findest und/oder keine Rechte hast, neue Events hinzuzufügen, kontaktiere bitte eure Administration.

## Neues Event erstellen

Um ein neues Event zu erstellen, kannst du entweder oben links das Dropdown-Menü für **Aktivität hinzufügen** nutzen, oder die Events-Seite links im Menü wählen und auf **:heavy_plus_sign: Event hinzufügen** klicken.

Es öffnet sich ein Formular, in dem du folgende Angaben machen musst:

- Kurztitel des Events
- Typ: Zur Auswahl stehen Lokal, National oder International. Die Auswahl kann über das [Vokabular](/admins/content/vocabulary/) angepasst werden
- Datum des Events
- Ort des Events

![Event.Formular](screenshots_events/event_hinzufügen.png)
///caption
Formular um ein Event in OSIRIS hinzuzufügen
///

Du kannst hier auch weitere Angaben machen und zum Beispiel einen längeren Titel angeben oder eine URL zum Event hinterlegen.

Wenn [Forschungsbereiche](/users/topics/) oder [Schlagwörter](/users/content/keywords/) in eurer Instanz aktiviert sind, kannst du im unteren Bereich des Formulars dein Event mit vorhandenen verknüpfen.

![Verknüpfung Events](screenshots_events/verknüpfung_events.png)
///caption
Falls aktiviert, kannst du dein Event auch mit Forschungsbereichen oder Schlagwörtern verknüpfen
///

![Erstelltes Event](screenshots_events/erstelltes_event.png)
///caption
So sieht dein erstelltes Event aus
///

Wie du siehst, kannst du dein Event natürlich noch bearbeiten oder auch wieder löschen. Die Eventbeschreibung steht auf der Detailseite oberhalb der weiteren Angaben. Längere Beschreibungen werden zunächst als Vorschau angezeigt. Über **Mehr anzeigen** öffnest du den vollständigen Text; **Weniger anzeigen** klappt ihn wieder ein. Bilder werden innerhalb der verfügbaren Breite und Bildschirmhöhe dargestellt.

## Formular und direkte Teilnahme

<!-- md:version 3.0.0 -->

Die Administration konfiguriert das gemeinsame Formular für alle Veranstaltungstypen. Felder, Beschriftungen und Reihenfolge können daher von den Beispielen abweichen. Dieselbe Konfiguration gilt, wenn du ein Event aus einer Aktivität heraus anlegst. Je nach Konfiguration kannst du eigene Datenfelder ausfüllen, Personen zuordnen und Initiativen oder Objectives verknüpfen. Die Detailansicht folgt der konfigurierten Feldauswahl und Reihenfolge.

Für ein eintägiges Event kannst du das Enddatum leer lassen; beim Speichern wird das Startdatum übernommen. Mit **Ich nehme teil** trägst du dich beim Anlegen direkt als teilnehmend ein. Bei bestehenden Events verwaltest du deine Teilnahme auf der Detailseite.

## Teilnahme an Events

Allen Nutzenden von OSIRIS werden die eingetragenen Events rechts auf der Startseite angezeigt. Über die Buttons **Interessiert** und **Teilnehmer** kann jeder User über einen Klick seine Teilnahme oder sein Interesse an der Veranstaltung festhalten.

![Anzeige Events](screenshots_events/anzeige_events.png)
///caption
So werden die eingetragenen Events in OSIRIS auf der Startseite eines jeden Users angezeigt
///

An der Zahl auf den Buttons siehst du, wie viele Nutzende ihre Teilnahme oder Interesse schon eingetragen haben. Wenn du auf den Eintrag zur Veranstaltung gehst, werden dir auch die Namen der Personen angezeigt.

![Anzeige Teilnehmer](screenshots_events/events_teilnehmer.png)
///caption
Auf der Seite des Events siehst du welche Personen aus deiner Einrichtung sich noch dafür interessieren oder sogar teilnehmen
///


## Personen zu einem Event einladen

<!-- md:version 3.0.0 -->

Du kannst andere Personen gezielt auf ein Event aufmerksam machen. Voraussetzung ist das Recht **Personen zu Events einladen** (`conferences.invite`). Wenn **Personen einladen** nicht angezeigt wird, wende dich an eure Administration.

1. Öffne die Detailseite des Events und klicke auf **Personen einladen**.
2. Suche im Auswahlfeld nach den gewünschten Personen. Du kannst mehrere Personen auswählen und einzelne Auswahlen wieder entfernen. Zur Auswahl stehen aktive Personen mit einem OSIRIS-Nutzernamen, außer dir selbst. Pro Versand sind bis zu **100 Personen** möglich.
3. Ergänze bei Bedarf eine **Persönliche Nachricht** mit bis zu **2000 Zeichen**. Die Nachricht wird allen ausgewählten Personen mitgeschickt und in der Einladung als Zitat angezeigt.
4. Klicke auf **Einladungen senden**. Mit **Abbrechen** oder dem Schließen des Dialogs kehrst du ohne Versand zum Event zurück.

Die ausgewählten Personen erhalten in ihrer OSIRIS-Inbox eine Nachricht mit deinem Namen, dem Eventtitel und gegebenenfalls deiner persönlichen Nachricht.

### Eine Einladung erhalten

Öffne die Einladung in deiner Inbox und klicke auf **Event ansehen**. Auf der Eventseite kannst du selbst deine Teilnahme oder dein Interesse bekunden und die Auswahl auch wieder zurücknehmen.

**Eine Einladung trägt dich nicht automatisch als teilnehmende oder interessierte Person ein.** Du kannst die Nachricht wie andere Inbox-Nachrichten als gelesen markieren oder löschen. Das Löschen ist keine Absage und verändert eine bereits eingetragene Teilnahme oder ein bestehendes Interesse nicht.

## Event mit einer Aktivität verknüpfen

Im unteren Bereich der Event-Seite hast du die Möglichkeit, das Event mit Aktivitäten zu verknüpfen.

![Aktivität verknüpfen](screenshots_events/events_aktivität.png)
///caption
Hier kannst du dem Event eine Aktivität hinzufügen
///

Mit einem Klick auf **:heavy_plus_sign: Beitrag hinzufügen** wirst du direkt zur [Aktivität hinzufügen](/users/content/create_content/) Seite weitergeleitet. Hier ist der Aktivitäts-Typ *Vortrag* vorausgewählt und schon passend für das Event ausgefüllt. 



Wenn von den Administratoren die Formulare entsprechend konfiguriert sind, kannst du bei der Erstellung einer Aktivität auch direkt das Event auswählen, mit dem die Aktivität verknüpft werden soll. In diesem Fall wird die Verknüpfung automatisch hergestellt und du musst sie nicht mehr manuell hinzufügen.

![Event-Auswahl direkt beim erstellen](screenshots_events/aktivität_hinzufügen.png)
///caption
Mit der Event-Auswahl kannst du die Verknüpfung zwischen Event und Aktivität schon bei der Erstellung der Aktivität herstellen. Dabei kannst du alle in OSIRIS eingetragenen Events durchsuchen und das passende auswählen. Über einen Knopf oben rechts kannst du auch ein neues Event erstellen, falls das passende Event noch nicht in OSIRIS eingetragen ist. Es wird dann automatisch ausgewählt und mit der Aktivität verknüpft.
///

Bei der Verknüpfung mit dem Event werden außerdem einige Daten der Aktivität automatisch vorausgefüllt. So wird zum Beispiel der Name der Veranstaltung und der Ort ausgefüllt und das Datum der Aktivität automatisch auf das Datum des Events gesetzt. Dadurch sparst du dir einiges an Zeit und musst diese Daten nicht mehr manuell eingeben. Natürlich kannst du die vorausgefüllten Daten auch noch anpassen, falls zum Beispiel der Vortrag nicht am selben Tag wie das Event stattfindet.

![Vorausgefüllte Daten](screenshots_events/event_ausgewählt.png)
///caption
Wenn du ein Event bei der Erstellung einer Aktivität auswählst, werden die Zeitspanne, der Name der Veranstaltung und Ort und Land automatisch vorausgefüllt. Die betroffenen Felder werden einige Sekunden lang grün umrandet und es erscheint ein Hinweistext, dass die Daten vom Event übernommen wurden.
///