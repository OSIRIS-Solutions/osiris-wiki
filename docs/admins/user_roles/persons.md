---
status: false
tags:
    - Einstellungen
    - Authentifizierung
    - Rollen&Rechte
---

# Personendaten verwalten

Auf der Seite Benutzer & Rollen &#8594 Personendaten kannst du alle Einstellungen vornehmen, die sich auf personenbezogene Daten in OSIRIS beschäftigen.

Unter **Allgemeine Einstellungen** kannst du die Gamifizierung von OSIRIS aktivieren, sodass *Errungenschaften* und *Coins* sichtbar sind, sowie die Metriken im Nutzendenprofil anschalten und bestimmen, wo die Profilbilder der Nutzenden gespeichert werden.

Unter **Datenfelder** kannst du die Felder einstellen, die auf einem Nutzenden-Profil angezeigt und ausgefüllt werden können. Weiter unten findest du, falls von euch erstellt, benutzerdefinierte Felder.

Die Seite **Mögliche Positionen** erlaubt es dir eine Liste möglicher Positionen für das Kollegium vorzudefinieren. Wenn du diese Option wählst, können Nutzende in ihrem Profil unter &#8594 Organisation für *Aktuelle Position* aus dieser Liste eine Option wählen. Bei Freitext können Nutzende selbstständig Positionen eintragen.

Unter **Schlagwörter** kannst du eine Liste von Wörtern definieren, die Nutzende in ihrem Profil unter &#8594 Forschung verwenden können, um ihre Tätigkeiten zu beschreiben. Du musst diese Funktion unter &#8594 Datenfelder aktivieren, indem du einen Haken für *Schlagwörter* setzt.

## Kontakt-Button einrichten

<!-- md:version 3.0.0 -->

Aktiviere unter **Personen → Allgemeine Einstellungen** den Kontakt-Button und wähle die erlaubten Kontaktwege: E-Mail, Slack, Microsoft Teams oder Matrix. Der Button verwendet die vorhandenen Profilangaben. Personen können unter **Profil bearbeiten → Kontakt** ihren bevorzugten Kontaktweg wählen oder den Button ausschalten. Ohne erlaubte und hinterlegte Kontaktmöglichkeit wird kein Button angezeigt.

## Funktionsaccounts kennzeichnen

<!-- md:version 3.0.0 -->

Öffne das Personenprofil und wähle **Bearbeiten → Account → Als Funktionsaccount kennzeichnen**. Dafür benötigst du das Recht zur Vergabe von Adminrechten (`admin.give-right`). Nutze die Kennzeichnung für technische Konten und gemeinsam genutzte Gruppenaccounts.

!!! warning "Vorhandene Zuordnungen prüfen"
    Vorhandene Inhalte und Verknüpfungen bleiben erhalten. Prüfe vor der Umstellung, ob sie einer natürlichen Person zugeordnet werden sollen.

Funktionsaccounts werden standardmäßig aus der Personenübersicht ausgeblendet; **Funktionsaccounts anzeigen** blendet sie wieder ein. Sie werden bei fachlichen Personenvorschlägen, automatischer Autorenzuordnung, Personenzahlen und personenbezogenen Auswertungen ausgeschlossen. Im Portfolio erscheinen sie weder in Personenlisten und Teams noch mit einer eigenen Profilseite. Die persönliche Aufforderung zur Quartalsfreigabe entfällt.

Anmeldung, Berechtigungen, administrative Benachrichtigungen und Änderungshistorien bleiben erhalten. Das Konto kann weiterhin Inhalte für andere pflegen und zur gemeinsamen Bearbeitung von Entwürfen eingeladen werden. Die Kennzeichnung bleibt beim Deaktivieren bestehen und wird von der LDAP-Synchronisierung nicht überschrieben.
