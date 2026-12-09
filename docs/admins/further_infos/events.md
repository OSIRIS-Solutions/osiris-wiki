---
tags:
- Events
---

# Events verwalten

Du kannst OSIRIS auch dafür nutzen, Events wie Konferenzen, Meetings oder sonstige Veranstaltungen zu verwalten und zu planen. Du kannst die Funktion unter **Einstellungen &#8594 Funktionen &#8594 Kalender und Events** aktivieren bzw. deaktivieren. 

![Events Funktion](screenshots/events_funktion.png)
///caption
Hier kannst du die Funktion **Events** deaktivieren, wenn du sie nicht nutzen möchtest
///

Unter dem Unterpunkt **Aktivitäten** kannst du den Rollen das Recht **Events erstellen und verwalten** zuordnen, sodass bestimmte Personen Events in OSIRIS erstellen können. 

Weitere Erklärungen zu Events findest du [hier](/users/events/). Die [Formular-Konfiguration](../content/events.md) beschreibt die Datenfelder und Darstellung.

## Berechtigung für Event-Einladungen

<!-- md:version 3.0.0 -->

Berechtigte Personen können Einladungen über die OSIRIS-Inbox verschicken. Vergib dazu in der [Rollen- und Rechteverwaltung](../user_roles/roles_rights.md) im Bereich **Aktivitäten, Journale und Events** das Recht **Personen zu Events einladen** (`conferences.invite`) an die gewünschten Rollen.

Die Event-Funktion muss aktiviert sein. Das Einladungsrecht ist unabhängig von `conferences.edit` und `conferences.delete`: Ein Event erstellen oder bearbeiten zu dürfen, reicht für das Versenden von Einladungen nicht aus. Auch wer ein Event angelegt hat, benötigt das Einladungsrecht. Berechtigte Personen können zu bestehenden Events einladen, ohne diese bearbeiten zu müssen.

Die Auswahl bietet aktive Personen mit Nutzernamen an; Selbst-Einladungen sind ausgeschlossen. Pro Versand sind bis zu 100 Personen und eine optionale gemeinsame Nachricht mit maximal 2000 Zeichen möglich. Eine Einladung erzeugt eine Inbox-Nachricht mit einem Link zum Event. Sie verändert weder die Teilnahmeliste noch die Liste interessierter Personen. Dafür ist keine zusätzliche Mail-Konfiguration erforderlich.

Den Ablauf für Einladende und Empfänger:innen erklärt die [Event-Anleitung](../../users/events.md#personen-zu-einem-event-einladen).
