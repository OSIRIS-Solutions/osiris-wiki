---
status: false
tags:
    - Einstellungen
---

# Optionale Funktionen

Im Admin-Bereich kannst du unter Einstellungen &#8594 Funktionen die Vielfalt an optionalen Funktionen in OSIRIS verwalten und diese entweder aktivieren oder deaktivieren. Dementsprechend werden die Funktionen im Menü links angezeigt. Bitte beachte, dass per default keine Rechte für diese Funktionen vergeben werden. Diese musst du im Admin-Bereich unter &#8594 Rollen und Rechte entsprechend vergeben.

Hier findest du eine Auflistung aller zur Verfügung stehenden Funktionen:

## Kernfunktionen

??? note "[OSIRIS Portfolio](https://wiki.osiris-app.de/topics/portfolio/)"
    Das OSIRIS-Portfolio ist eine öffentlich zugängliche Website, die die Forschungsaktivitäten deines Instituts präsentiert. Wenn du das Portfolio hier aktivierst, kannst du die Sichtbarkeitseinstellungen von Nutzerprofilen, Aktivitäten und mehr verwalten. Außerdem wird die Portfolio-API aktiviert, die nur die ausgewählten Informationen bereitstellt. 

??? note "[Projekte&Anträge](https://wiki.osiris-app.de/admins/content/projects/)"
     OSIRIS kann komplette Projektlebenszyklen verwalten, von der Antragstellung bis zum Projektbericht. Durch die Aktivierung dieser Funktion kannst du Projekte und Anträge innerhalb von OSIRIS erstellen und verwalten. Es ist möglich, eigene Projekttypen zu definieren und Datenfelder zu verwalten. 

??? note "[Nagoya-Protocol Compliance](https://wiki.osiris-app.de/topics/nagoya/)"
    Das Nagoya-Protokoll ist ein internationales Abkommen, das darauf abzielt, eine gerechte und ausgewogene Aufteilung der Vorteile aus der Nutzung genetischer Ressourcen sicherzustellen. OSIRIS kann so konfiguriert werden, dass die Einhaltung des Nagoya-Protokolls gewährleistet ist.

??? note "[Lehrveranstaltungen](https://wiki.osiris-app.de/users/courses/)"
     Es ist möglich, Lehrveranstaltungen (z.B. an Universitäten) zentral zu verwalten und sie Aktivitäten wie Vorlesungen oder Seminaren hinzuzufügen. Durch die Aktivierung dieser Funktion kannst du Lehrveranstaltungen innerhalb von OSIRIS erstellen und verwalten. Um Lehrveranstaltungen in Aktivitäten zu verwenden, nutze das Datenfeld für Lehrveranstaltungen. 

??? note "[Forschungsbereiche](https://wiki.osiris-app.de/users/topics/)"
     Forschungsbereiche können in OSIRIS dazu verwendet werden, thematische Schwerpunkte wissenschaftlicher Forschung von Forschenden oder Forschungsgruppen zu definieren. Als Admin kannst du den Begriff *Forschungsbereiche* hier ändern und euren Bedürfnissen anpassen.

??? note "[Infrastrukturen](https://wiki.osiris-app.de/users/infrastructures/)"
     Forschungsinfrastrukturen sind zentrale Ressourcen wie Geräte, Anlagen, Daten, Bibliotheken oder virtuelle Plattformen. Als Admin kannst du den Begriff *Forschungsbereiche* hier ändern und euren Bedürfnissen anpassen.

??? note "[Events](https://wiki.osiris-app.de/users/events/)"
     Über die Events-Funktion können Konferenzen, Meetings oder ähnliches in OSIRIS dokumentiert werden und mit Personen und Aktivitäten verknüpft werden.

??? note "[Schlagwörter](https://wiki.osiris-app.de/admins/content/keywords/)"
     Schlagwörter können verwendet werden, um Aktivitäten, Projekte und Events zu kennzeichnen und zu kategorisieren. Nach der Aktivierung kannst du Schlagwörter im Inhalte-Bereich des Admin-Panels verwalten. 

??? note "[Forschungsreisen](https://wiki.osiris-app.de/admins/travel/)"
     Dieses Add-on benötigt einen Aktivitätstypen, dessen ID *travel* ist und der mindestens die folgenden Datenfelder hat: *status* und *countries* oder *country*. 

## Reporting & Qualität

??? note "[Quartalsweise Berichterstattung](/users/reporting/quarterly-reporting/)"
     OSIRIS erinnert Nutzende alle 3 Monate daran, ihre Aktivitäten zu aktualisieren und für die Berichterstattung zu übermitteln. Im Controlling-Dashboard gibt es dann eine Übersicht über alle Personen, die ihre Daten noch nicht aktualisiert haben. 

??? note "[Qualitäts-Workflows](https://wiki.osiris-app.de/admins/workflows/workflows/)"
     Du kannst einen Qualitäts-Workflow für Aktivitäten aktivieren. Das bedeutet, dass Nutzende ihre Aktivitäten zur Überprüfung einreichen können und ein Admin oder Editor diese dann genehmigen oder ablehnen kann.

??? note "[Journale](/users/activities/journals/)"
     Hier kannst du die Funktion *Journale* nach euren Bedürfnissen umbenennen und den **automatischen Download von Metriken** aktivieren/deaktivieren.

??? note "[Entwürfe](https://wiki.osiris-app.de/users/content/drafts/)"
     Durch diese Funktion können Nutzende ihre Aktivitäten als Entwürfe speichern und später vervollständigen.

## Importe & Externe Funktionen

??? note "Importe"
     Hier kannst du den Import über OpenAlex erlauben. Der Google-Scholar-Import ist deaktiviert, weil Google automatisierte Abrufe blockiert. Gespeicherte Google-Scholar-IDs und Links auf die externen Profile bleiben erhalten.

## Profile & Gäste

??? note "Neue Publikationen"
    Hier kannst du die **Anzeige von den neusten Publikationen**  auf der Startseite von Nutzenden aktivieren/deaktivieren
    
??? note "Neue Kolleg:innen"    
     Hier kannst du die Anzeige von **neuen Kolleg:innen** auf der Startseite von Nutzenden aktivieren/deaktivieren.

??? note "Gästeformulare"
      <!-- md:beta -->
    Hier kannst du aktivieren, ob Gäste in OSIRIS angemeldet werden können und ob es externe Gästeformulare geben soll, um die Registrierung abzuschließen.

## Initiativen und Objectives

<!-- md:version 3.0.0 -->

Hier kannst du Initiativen aktivieren. Das Institut kann sie über die Sprachverwaltung beispielsweise „Missionen“ oder „Arbeitsgruppen“ nennen. Objectives sind eine optionale Untergliederung ohne eigenen Funktionsschalter. Formular und Zuordnungsfelder richtest du anschließend unter [Initiativen konfigurieren](../content/initiatives.md) ein; prüfe außerdem die Rechte der vorgesehenen Rollen.
