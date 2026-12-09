---
title: Anmeldung und Account
tags:
  - Authentifizierung
  - Nutzerverwaltung
  - Profil
---

# Anmeldung und Account

<!-- md:version 3.0.0 -->

Welche Anmeldeoptionen du siehst, hängt von eurer Einrichtung ab. Mit dem Auth-Addon meldest du dich mit deinem OSIRIS-Nutzernamen und Passwort an; mit LDAP verwendest du deinen Einrichtungsaccount. Ist Single Sign-On (SSO) eingerichtet, führt die zusätzliche Schaltfläche zum jeweiligen Anbieter. Im Parallelbetrieb kannst du beide Anmeldewege für dasselbe Profil nutzen.

!!! tip "Öffentliches Portfolio"
    Wenn eure Einrichtung das öffentliche OSIRIS Portfolio aktiviert hat, bietet die Anmeldeseite einen eigenen Einstieg dorthin. Dafür brauchst du keine Anmeldung. Dieser Einstieg öffnet die öffentliche Forschungsdarstellung.

## Vorhandenen Account mit SSO verknüpfen

Die Verknüpfung steht im Parallelbetrieb mit dem Auth-Addon zur Verfügung.

1. Melde dich mit deinem bisherigen OSIRIS-Nutzernamen und Passwort an.
2. Öffne dein eigenes Profil unter **Bearbeiten → Account**.
3. Wähle **Single Sign-On verknüpfen** und bestätige dein aktuelles OSIRIS-Passwort.
4. Melde dich beim SSO-Anbieter mit dem gewünschten Konto an.
5. Prüfe die angezeigte E-Mail-Adresse und bestätige die Verknüpfung.

Dein bestehendes Profil und alle Zuordnungen bleiben erhalten. Die E-Mail-Adresse wird vom Anbieter übernommen und bei späteren SSO-Anmeldungen aktualisiert, wenn der Anbieter eine gültige Adresse liefert. Dein bisheriges OSIRIS-Passwort kannst du weiterhin verwenden. Bereits ausgestellte Passwort-Rücksetzlinks und gespeicherte Anmeldungen über „Angemeldet bleiben“ werden beim Verknüpfen ungültig.

!!! warning "Bestehendes Profil verwenden"
    Wenn du SSO zuerst über die Anmeldeseite aufrufst und dein Konto noch nicht verknüpft ist, wähle **Ein bestehendes Konto verknüpfen**. Melde dich anschließend mit deinem OSIRIS-Account an und folge den Schritten oben. Lege für ein vorhandenes Profil keinen zweiten Account an. Gleiche E-Mail-Adressen führen nicht automatisch zur Verknüpfung.

Ein SSO-Konto kann nur mit einem OSIRIS-Profil verbunden werden. Liefert der Anbieter beim Verknüpfen keine gültige E-Mail-Adresse oder ist die Anfrage abgelaufen, starte den Vorgang erneut beziehungsweise wende dich an eure Administration.

## Neuen Account registrieren

=== "Mit SSO"

    1. Wähle auf der Anmeldeseite den SSO-Anbieter und melde dich dort an.
    2. Wenn du noch kein OSIRIS-Profil hast, bestätige **Erstelle ein neues Profil**.
    3. Prüfe oder ergänze deinen OSIRIS-Nutzernamen, Vor- und Nachnamen sowie die Profilangaben. Eine gültige E-Mail-Adresse des Anbieters wird übernommen und kann im Registrierungsformular nicht geändert werden; fehlt sie, trägst du sie selbst ein.
    4. Gib den Registrierungstoken ein, falls eure Einrichtung einen verlangt, und schließe die Registrierung ab.

    Erst danach bist du in OSIRIS angemeldet. Bei dieser Registrierung wird zunächst kein lokales OSIRIS-Passwort erstellt.

=== "Mit OSIRIS-Passwort"

    Wähle auf der Anmeldeseite **Account erstellen**. Gib gegebenenfalls zunächst den Registrierungstoken ein und fülle anschließend das Formular mit Nutzernamen, Passwort und Profilangaben aus.

Ist die Selbstregistrierung deaktiviert, kannst du keinen neuen Account selbst anlegen. Wende dich in diesem Fall an eure Administration. Ein bereits vorhandener Account kann im Parallelbetrieb weiterhin mit SSO verknüpft werden.

## Lokales Passwort setzen oder ändern

Bei Nutzung des Auth-Addons findest du die Passwortverwaltung in deinem eigenen Profil unter **Bearbeiten → Account**. Sie steht auch nach einer SSO-Anmeldung zur Verfügung.

- **Passwort ändern:** Gib dein bisheriges Passwort sowie das neue Passwort zweimal ein und speichere die Änderungen.
- **OSIRIS-Passwort festlegen:** Wenn dein Account noch kein lokales Passwort hat, trage das neue Passwort zweimal ein und speichere. Ein altes Passwort ist dann nicht erforderlich.

Damit kannst du dich im Parallelbetrieb zusätzlich mit deinem OSIRIS-Nutzernamen und Passwort anmelden. Falls ein Passwort bei einer früheren Umstellung entfernt wurde, musst du es neu setzen. Bei ausschließlich SSO oder LDAP wird diese lokale Passwortverwaltung nicht angeboten.

## Passwort vergessen

Bei Nutzung des Auth-Addons wählst du auf der Anmeldeseite **Passwort vergessen** und gibst die im OSIRIS-Profil gespeicherte E-Mail-Adresse ein. Das funktioniert im Parallelbetrieb auch für SSO-Accounts. Öffne den Link aus der E-Mail, während du in OSIRIS abgemeldet bist, und setze ein neues Passwort.

!!! note "Neutrale Rückmeldung"
    OSIRIS zeigt dieselbe Bestätigung für unbekannte E-Mail-Adressen, erfolgreich versandte Anfragen und erneute Anfragen innerhalb von zehn Minuten. Innerhalb dieser Wartezeit wird keine weitere E-Mail verschickt; der bereits ausgestellte Rücksetzlink bleibt gültig.

Berechtigte Admins können ebenfalls einen Rücksetzlink für dich erzeugen. Das setzt ein lokales OSIRIS-Passwort zurück; dein Passwort beim SSO-Anbieter oder im LDAP wird dadurch nicht geändert.
