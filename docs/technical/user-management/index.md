---
tags:
  - Nutzerverwaltung
  - LDAP
  - Authentifizierung
  - OAUTH2
---

# Nutzerverwaltung

Die grundlegende Anmeldemethode wird in `CONFIG.php` über `USER_MANAGEMENT` gewählt. Personenprofile und ihre Zuordnungen werden in OSIRIS gespeichert.

| Wert | Anmeldemethode | Dokumentation |
| --- | --- | --- |
| `LDAP` | Anmeldung über Microsoft Active Directory oder OpenLDAP; grundlegende Personendaten werden synchronisiert. | [LDAP-Schnittstelle](ldap.md) |
| `AUTH` | Lokale Accounts mit OSIRIS-Passwort; Selbstregistrierung kann deaktiviert werden. | [Auth-Addon](auth.md) |
| `OAUTH` | Single Sign-On über OpenID Connect. | [OAuth und OpenID Connect](oauth2.md) |

## Auth-Addon und SSO parallel nutzen

<!-- md:version 3.0.0 -->

Bei `USER_MANAGEMENT = 'AUTH'` aktiviert ein zusätzlich konfigurierter OAuth-Provider SSO als weitere Login-Option. Ein bestehender Account kann ausdrücklich verknüpft werden; Profil, Zuordnungen und vorhandenes OSIRIS-Passwort bleiben erhalten. Neue SSO-Nutzende durchlaufen eine bestätigte Registrierung mit den gleichen Selbstregistrierungs- und Token-Einstellungen.

!!! note "SSO konfigurieren"
    `OAUTH` ist der Konfigurationswert für alleinige SSO-Anmeldung. `OAUTH2` ist kein Wert für `USER_MANAGEMENT`. Der Parallelbetrieb mit SSO setzt `AUTH` voraus.

- [Technische Einrichtung von SSO](oauth2.md)
- [Selbstregistrierung und Registrierungstoken verwalten](../../admins/user_roles/manage_authentication.md)
- [Anmeldung und Account für Nutzende](../../users/account.md)
