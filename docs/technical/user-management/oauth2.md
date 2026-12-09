---
tags:
  - Nutzerverwaltung
  - Authentifizierung
  - OAUTH2
title: OAuth und OpenID Connect
---

# Anmeldung mit OAuth und OpenID Connect

<!-- md:version 3.0.0 -->
<!-- md:feature -->

OSIRIS unterstützt Single Sign-On (SSO) über **OpenID Connect**. Die Anmeldung kann parallel zum [Auth-Addon](auth.md) oder als alleinige Anmeldemethode verwendet werden. Die Einrichtung erfolgt in `CONFIG.php`; die Registrierung wird zusätzlich über die [Authentifizierungseinstellungen](../../admins/user_roles/manage_authentication.md) gesteuert.

## Anmeldemethode wählen

=== "Parallelbetrieb mit Auth-Addon"

    ```php title="CONFIG.php"
    define('USER_MANAGEMENT', 'AUTH');
    ```

    Mit zusätzlich konfiguriertem `OAUTH` zeigt die Login-Seite sowohl Benutzername und OSIRIS-Passwort als auch die SSO-Schaltfläche. Bestehende Accounts werden von den Nutzenden selbst verknüpft. Ein vorhandenes lokales Passwort bleibt erhalten.

=== "Ausschließlich SSO"

    ```php title="CONFIG.php"
    define('USER_MANAGEMENT', 'OAUTH');
    ```

    Die Login-Seite bietet ausschließlich SSO an. Die lokale Passwortverwaltung und die Verknüpfung über ein OSIRIS-Passwort setzen `AUTH` voraus.

!!! note "Konfigurationswert"
    Der Wert heißt `OAUTH`, nicht `OAUTH2`. Der Parallelbetrieb ist für `AUTH` implementiert; `LDAP` bietet diese zusätzliche SSO-Anmeldung nicht an.

## Provider konfigurieren

Die folgenden Angaben werden zusätzlich zur gewählten Anmeldemethode benötigt. Alle Werte sind Platzhalter; `CLIENT_ID` und `CLIENT_SECRET` stammen aus der Client-Konfiguration eures Providers.

```php title="CONFIG.php"
define('OAUTH', 'Keycloak');
define('CLIENT_ID', 'DEINE_CLIENT_ID');
define('CLIENT_SECRET', 'DEIN_CLIENT_SECRET');
define('REDIRECT_URI', 'https://osiris.example.org/user/oauth-callback');
define('AUTHORITY', 'https://idp.example.org/realms/osiris/protocol/openid-connect');
define('SCOPES', 'openid profile email');
```

| Konstante | Bedeutung |
| --- | --- |
| `OAUTH` | Beschriftung der SSO-Schaltfläche, etwa `Life Science Login`, `Keycloak` oder `Microsoft`. Der Text wählt keinen Provider-Treiber aus. |
| `CLIENT_ID` | Kennung des beim Provider eingerichteten Clients. |
| `CLIENT_SECRET` | Geheimnis dieses Clients. |
| `REDIRECT_URI` | Vollständige Callback-URL dieser OSIRIS-Instanz; bei Installation in einem Unterverzeichnis einschließlich dieses Pfads. Beim Provider dieselbe URL eintragen. Der OSIRIS-Routenpfad ist `/user/oauth-callback`. |
| `AUTHORITY` | Provider-URL für die OpenID-Connect-Discovery. Ein abschließendes `/protocol/openid-connect` wird vor der Discovery entfernt. |
| `SCOPES` | Durch Leerzeichen getrennte Scopes. Für Keycloak und Life Science Login: `openid profile email`. |

Für Microsoft kann die Provider-Konfiguration beispielsweise so aussehen:

```php title="CONFIG.php – Microsoft"
define('OAUTH', 'Microsoft');
define('AUTHORITY', 'https://login.microsoftonline.com/common');
define('SCOPES', 'openid profile email User.Read');
```

`CLIENT_ID`, `CLIENT_SECRET` und `REDIRECT_URI` werden auch hier benötigt. Bei `login.microsoftonline.com` ergänzt OSIRIS für die Discovery `/v2.0`, sofern dieser Suffix fehlt. Die OpenID-Connect-Anbindung verwendet den Authorization-Code-Flow mit PKCE (`S256`) und prüft unter anderem State, Nonce und das ID-Token.

!!! warning "Abhängigkeiten aktualisieren"
    Die Anmeldung benötigt `jumbojett/openid-connect-php` (in `composer.json`: `^1.0`). Installiere beim [Upgrade](../update.md) die Abhängigkeiten aus der mitgelieferten `composer.lock` mit `composer install`.

## Accounts zuordnen und registrieren

Im Parallelbetrieb werden vorhandene Accounts **nicht automatisch anhand gleicher E-Mail-Adressen oder Nutzernamen zusammengeführt**. Die Person meldet sich zunächst mit ihrem bestehenden OSIRIS-Account an und verknüpft SSO unter **Bearbeiten → Account**. Der Ablauf verlangt das aktuelle OSIRIS-Passwort, die Anmeldung beim Provider und eine abschließende Bestätigung. Dabei wird eine gültige E-Mail-Adresse vom Provider benötigt und ins Profil übernommen. Frühere Passwort-Rücksetzlinks und gespeicherte „Angemeldet bleiben“-Tokens werden ungültig; das lokale Passwort bleibt bestehen.

Die dauerhafte Zuordnung steht im Personenprofil unter `sso.issuer` und `sso.subject`. Ein eindeutiger zusammengesetzter Index verhindert die mehrfache Verwendung derselben Identität. Änderungen der externen E-Mail-Adresse oder des externen Nutzernamens erzeugen dadurch kein neues Profil. Bei späteren SSO-Anmeldungen wird eine gültige Provider-E-Mail erneut übernommen.

Neue SSO-Nutzende bestätigen die Kontoerstellung ausdrücklich und ergänzen die Profilangaben. Erst nach erfolgreicher Registrierung erhalten sie eine OSIRIS-Sitzung. Selbstregistrierung und ein gesetzter Registrierungstoken gelten auch für diesen Ablauf. Ein lokales Passwort wird dabei zunächst nicht angelegt; im Parallelbetrieb kann die Person es anschließend selbst setzen.

!!! note "Bisherige reine OAuth-Installationen"
    Nur bei `USER_MANAGEMENT = 'OAUTH'` versucht OSIRIS beim ersten Login eine einmalige Zuordnung über den bisherigen Nutzernamen: den Teil vor `@` aus `preferred_username` beziehungsweise der E-Mail-Adresse. Bei Microsoft wird die E-Mail-Adresse bevorzugt. Diese Übernahme gilt nur für Profile ohne SSO-Verknüpfung und ohne Eintrag in der lokalen Account-Sammlung. Anschließend erfolgt die Zuordnung über Issuer und Subject.

Die Anleitung für Nutzende steht unter [Anmeldung und Account](../../users/account.md).
