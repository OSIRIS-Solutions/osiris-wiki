---
title: Auth-Addon
tags:
  - Nutzerverwaltung
  - Authentifizierung
---


# Nutzerverwaltung mit Auth-Addon

<!-- md:version 1.0.0 --> 
<!-- md:feature -->

Um die OSIRIS-eigene Nutzerauthentifizierung zu nutzen, muss nur folgende Einstellung in der `CONFIG.php` angepasst werden:

```php title="CONFIG.php"
define('USER_MANAGEMENT', 'AUTH');
```

Die Nutzer-Authentifizierung findet jetzt über das OSIRIS-Addon statt. LDAP-Konfiguration muss demnach nicht vorgenommen werden.


## Migration der Nutzerverwaltung

Sowohl LDAP als auch das Auth-Addon kümmern sich um die **Authentifizierung** der Nutzer. Bei LDAP werden grundlegende Nutzerdaten ebenfalls aus dem Active Directory synchronisiert, beim Auth müssen diese vom Nutzer bei der Registrierung angelegt werden. **Die eigentlichen Nutzerdaten werden aber immer in OSIRIS gespeichert.**
Das führt dazu, dass sich im Nachhinein leicht von Auth auf LDAP migriert werden kann. Dabei muss nur beachtet werden, dass die **Nutzernamen mit denen im LDAP identisch sind**.
Dadurch weiß das System später noch, welcher Nutzer zu welchem Account gehört.

## Zusätzliche Anmeldung mit Single Sign-On

<!-- md:version 3.0.0 -->

Mit `USER_MANAGEMENT = 'AUTH'` kann ein [OpenID-Connect-Provider](oauth2.md) zusätzlich konfiguriert werden. Die Login-Seite bietet dann das OSIRIS-Passwort und SSO parallel an. Bestehende Nutzende verknüpfen ihr eigenes Profil unter **Bearbeiten → Account**, bestätigen dabei ihr OSIRIS-Passwort und schließen die Verknüpfung nach dem Provider-Login ausdrücklich ab. Profil und Zuordnungen bleiben erhalten, die E-Mail-Adresse wird vom SSO-Anbieter übernommen.

Ein vorhandenes lokales Passwort bleibt beim Verknüpfen erhalten. Direkt über SSO registrierte Personen können in ihren Account-Einstellungen ein OSIRIS-Passwort setzen. Auch „Passwort vergessen“ und der Reset durch berechtigte Admins funktionieren im Parallelbetrieb für SSO-Accounts. Früher entfernte Passwörter müssen neu gesetzt werden.

Die [Einstellungen zur Selbstregistrierung und zum Registrierungstoken](../../admins/user_roles/manage_authentication.md) gelten auch für neue SSO-Accounts. Eine bestehende Person kann ihren Account unabhängig von einer deaktivierten Selbstregistrierung verknüpfen.

[Schritt-für-Schritt-Anleitung für Nutzende](../../users/account.md)
