---
tags:
  - Nutzerverwaltung
  - Authentifizierung
---

# Authentifizierung verwalten

Unter **Administration → Authentifizierung** (`/admin/authentication`) legst du fest, ob und unter welchen Bedingungen sich neue Personen registrieren können. Die technische Anmeldemethode und der SSO-Provider werden in `CONFIG.php` eingerichtet; siehe [Nutzerverwaltung](../../technical/user-management/index.md).

## Selbstregistrierung und Token

| Einstellung | Wirkung |
| --- | --- |
| **Selbstregistrierung** aktiviert | Personen können selbst ein neues Konto erstellen. Ein gegebenenfalls gesetzter Token bleibt erforderlich. |
| **Selbstregistrierung** deaktiviert | Es können keine neuen Accounts über die Selbstregistrierung angelegt werden. |
| **Authentifizierungs-Token** ausgefüllt | Neue Registrierungen benötigen den aktuellen Token. |
| **Authentifizierungs-Token** leer | Für die Registrierung wird kein Token verlangt. |

Der Token kann kopiert oder über **Generate** neu erzeugt werden. Übernimm Änderungen mit **Speichern**. Nach einem Tokenwechsel können neue Registrierungen nur noch mit dem aktuellen Token abgeschlossen werden. Bestehende Accounts benötigen ihn nicht für die Anmeldung.

!!! warning "Offene Registrierung"
    Bei aktivierter Selbstregistrierung ohne Token kann jede Person mit Zugriff auf die Instanz ein Konto erstellen. Wähle die Einstellungen passend zum vorgesehenen Nutzerkreis.

## Registrierung und Verknüpfung mit SSO

<!-- md:version 3.0.0 -->

Die Einstellungen gelten auch für neue SSO-Accounts. Eine erfolgreiche Anmeldung beim Provider allein erstellt noch kein OSIRIS-Profil: Die Person bestätigt die Neuanlage, ergänzt die Angaben und gibt bei Bedarf den Registrierungstoken ein. Ist die Selbstregistrierung deaktiviert, wird auch die neue SSO-Registrierung abgewiesen.

Im Parallelbetrieb mit dem Auth-Addon können bestehende Nutzende ihr eigenes Profil weiterhin mit SSO verknüpfen, auch wenn die Selbstregistrierung deaktiviert ist. Die Verknüpfung verlangt die Anmeldung mit dem eigenen OSIRIS-Account, dessen Passwort und die abschließende Bestätigung nach dem Provider-Login. Gleiche E-Mail-Adressen führen nicht zu einer automatischen Zusammenführung.

Das vorhandene OSIRIS-Passwort bleibt erhalten. Direkt über SSO registrierte Personen können unter **Bearbeiten → Account** ein lokales Passwort festlegen, solange `USER_MANAGEMENT = 'AUTH'` verwendet wird. Auch **Passwort vergessen** und der administrative Passwort-Reset stehen dann für SSO-Konten zur Verfügung. Beim Verknüpfen und bei späteren SSO-Anmeldungen wird eine gültige Provider-E-Mail ins Profil übernommen; dorthin geht auch die Passwort-Reset-Mail.

Für den administrativen Reset ist das Recht `user.password-reset` erforderlich. Die vorhandene [Anleitung mit Screenshots](../further_infos/reset-password.md) beschreibt den Ablauf.

[Anleitung für Nutzende: Anmeldung und Account](../../users/account.md)
