---
tags:
  - Upgrade
  - MongoDB
  - Backup
  - Composer
---


# Upgrade auf die neueste Version

Um auf die neueste Version von OSIRIS zu aktualisieren, folge bitte den folgenden Schritten.

## Schritt 1: Backup

Bevor du mit dem Upgrade beginnst, solltest du ein Backup deiner Datenbank und deiner Dateien erstellen. Dies ist wichtig, falls etwas schief geht und du auf die vorherige Version zurückgreifen musst. Das Backup sollte auf einem externen Speichergerät gespeichert werden, um sicherzustellen, dass es nicht verloren geht. Dazu benutzt du das in MongoDB integrierte Backup-Tool wie folgt:


```bash
mongodump --db osiris
```
Dieser Befehl erstellt ein Backup der Datenbank "osiris" in einem Verzeichnis namens "dump" im aktuellen Arbeitsverzeichnis. Falls deine Datenbank anders heißt, ersetze "osiris" durch den entsprechenden Namen.

Du kannst das Backup auch in einem anderen Verzeichnis speichern, indem du den Parameter "--out" verwendest:

```bash
mongodump --db osiris --out /path/to/backup

```
Für ein Backup der Dateien kannst du einfach das gesamte OSIRIS-Verzeichnis kopieren und an einem sicheren Ort speichern. Der wichtigste Ordner ist der "uploads"-Ordner, in dem alle Dateien, die von Nutzenden hochgeladen wurden, gespeichert sind. Falls Nutzerfotos nicht in der Datenbank gespeichert werden, solltest du auch den `img/users`-Ordner sichern.


```bash
zip -r osiris_backup.zip /path/to/osiris

# oder einzelne Ordner
zip -r uploads_backup.zip /path/to/osiris/uploads
zip -r img_users_backup.zip /path/to/osiris/img/users
```

## Schritt 2: Herunterladen der neuesten Version von GitHub

Um die neueste Version von OSIRIS herunterzuladen, kannst du das [GitHub-Repository](https://github.com/OSIRIS-Solutions/osiris) verwenden. Navigiere dazu in das Verzeichnis, in dem OSIRIS installiert ist, und führe den folgenden Befehl aus:

```bash
git pull
```

Dieser Befehl lädt die neueste Version von OSIRIS herunter und aktualisiert dein lokales Repository. Falls es Konflikte gibt, musst du diese manuell lösen, bevor du fortfährst.

## Schritt 3: Aktualisieren der Abhängigkeiten mit Composer

Nachdem du die neueste Version von OSIRIS heruntergeladen hast, musst du die Abhängigkeiten aktualisieren. Dazu kannst du Composer verwenden:

```bash
composer install
```

Dieser Befehl installiert die in der mitgelieferten `composer.lock` festgelegten Versionen. Verwende beim Upgrade nicht ersatzweise `composer update`: Das würde die Abhängigkeiten neu auflösen und die Lockdatei verändern.

<!-- md:version 3.0.0 -->

Für die OpenID-Connect-Anmeldung ist `jumbojett/openid-connect-php` hinzugekommen (`^1.0` in `composer.json`). Aktualisiere deshalb auch bei bestehenden SSO-Installationen die Composer-Abhängigkeiten.

## Schritt 4: Datenbank migrieren

<!-- md:version 3.0.0 -->

Nach Bereitstellung der Programmdateien und Abhängigkeiten kannst du die Datenbank über die Weboberfläche oder die Kommandozeile aktualisieren. Beide Wege führen dieselben Migrationsschritte aus.

=== "Weboberfläche"

    Rufe OSIRIS mit einem Account auf, der das Recht `admin.see` besitzt. Bei ausstehender Migration erscheint der Hinweis auf die neue Version. Starte das Upgrade mit **OSIRIS aktualisieren**. Lade die Seite während der Migration nicht neu und schließe sie nicht. Prüfe anschließend den Migrationsbericht.

=== "Kommandozeile"

    Der lokale Serverzugriff berechtigt zur Migration; ein OSIRIS-Adminaccount oder `CRON_SECRET` ist nicht erforderlich. Der Befehl verwendet die `CONFIG.php` im OSIRIS-Verzeichnis, unabhängig vom aktuellen Arbeitsverzeichnis. Führe die folgenden Befehle im OSIRIS-Verzeichnis aus:

    ```bash
    # Installierte und bereitgestellte Version prüfen, ohne Datenänderungen
    php bin/migrate.php --status

    # Migration mit deutschem Bericht ausführen
    php bin/migrate.php --lang=de
    ```

    Alternativ lässt sich der Bericht in eine Datei schreiben:

    ```bash
    php bin/migrate.php --lang=de > migration.log 2>&1
    ```

    Ohne `--lang` ist der Bericht auf Englisch. `--help` zeigt die Hilfe, ohne Konfiguration oder Datenbank zu laden. Exit-Codes: `0` bei Erfolg beziehungsweise bereits aktuellem Stand, `1` bei Fehlern und `2` bei ungültigen Argumenten. `--status` liefert auch bei ausstehendem Upgrade `0`; beachte deshalb zusätzlich die ausgegebenen Versionsangaben.

    !!! note "PHP auf der Kommandozeile"
        Auch das CLI-PHP benötigt die MongoDB-Erweiterung und Zugriff auf die konfigurierte Datenbank. Mit `php --ini` und `php --ri mongodb` prüfst du die CLI-Konfiguration. Der Befehl aktualisiert eine bestehende Installation; eine fehlende oder ungültige Datenbankversion sowie Downgrades werden abgewiesen.

Die Zielversion wird erst nach Abschluss aller Migrationsschritte gespeichert.

## Schritt 5: Abschluss

Nachdem die Migration abgeschlossen ist, solltest du die neueste Version von OSIRIS erfolgreich installiert haben. Du kannst jetzt die Web-Oberfläche von OSIRIS aufrufen und überprüfen, ob alles wie erwartet funktioniert. Falls es Probleme gibt, kannst du das Backup verwenden, um auf die vorherige Version zurückzugreifen.

## Datenmodelländerungen in 3.0

<!-- md:version 3.0.0 -->

### Sprachfelder

Die bisher getrennten englischen und deutschen Texte werden in Sprachobjekte überführt. Bestehende einfache Texte werden dabei als Englisch behandelt; bisherige deutsche Angaben werden als optionale Übersetzungen übernommen. Bereits vorhandene Sprachwerte bleiben erhalten; alte deutsche Werte ergänzen eine leere deutsche Übersetzung. Die übernommenen `*_de`-Felder werden entfernt.

| Sammlung / Konfiguration | Betroffene Felder |
| --- | --- |
| `persons` | `position`, `research_profile`, `biography`, `education`; `research` als Liste von Sprachobjekten |
| `groups` | `name`, `description`; in `research` jeweils `title`, `subtitle`, `info` |
| `adminGeneral`, Schlüssel `staff` | `value.positions`: Positionsvokabular als Liste von Sprachobjekten |
| `projects`, `proposals` | `name`, `title`, `abstract` |
| `infrastructures` | `name`, `subtitle`, `description` |

Beispiel für einen Projekttitel:

```json title="Vor der Migration"
{"title": "Research project", "title_de": "Forschungsprojekt"}
```

```json title="Nach der Migration"
{"title": {"en": "Research project", "de": "Forschungsprojekt"}}
```

Passe eigene Schnittstellenanbindungen, Exporte und Datenbankabfragen an: Ein skalares `title` oder ein separates `title_de` entspricht danach beispielsweise `title.en` beziehungsweise `title.de`.

Personenprofile, Organisationseinheiten und das Positionsvokabular werden beim allgemeinen Upgrade mitmigriert. Für einen gesonderten oder wiederholten Durchlauf steht die Webroute `/migrate/localization` mit dem Recht `admin.see` bereit. Projekt-, Antrags- und Infrastrukturtexte werden in den jeweiligen Formularmigrationen umgestellt.

!!! note "Forschungsinteressen prüfen"
    Die Migration ordnet bisherige englische und deutsche Listen unter `persons.research` und `persons.research_de` anhand ihrer Position einander zu. Bei unterschiedlichen Listenlängen meldet der Bericht die betroffenen Datensätze; vorhandene Einträge bleiben erhalten. Prüfe in diesem Fall die inhaltliche Zuordnung der Übersetzungen.

### Formularkonfigurationen und eigene Datenfelder

Das Upgrade übernimmt bestehende Projekt- und Antragsformulare in die neue `fields`-Konfiguration je Phase. Abschnitte, Reihenfolge und Pflichtfelder werden berücksichtigt; ein vorhandenes Kommentarfeld wird ans Ende gesetzt. Die bisherigen `modules` bleiben während der Umstellung erhalten. Infrastrukturfelder werden ebenfalls übernommen; Events, Deadlines und Initiativen erhalten die vorbereiteten Formulardefinitionen. Bereits vorhandene Definitionen werden durch die jeweilige Migration berücksichtigt.

Die Umstellung eigener Textfelder auf Mehrsprachigkeit ist eine separate Aktion in der Datenfeldverwaltung. Das allgemeine Upgrade oder das normale Speichern einer Feldkonfiguration konvertiert solche Felder nicht automatisch.

### Bestehende SSO-Anbindung

Prüfe beim Upgrade auch die [OpenID-Connect-Konfiguration](user-management/oauth2.md), insbesondere den Callback `/user/oauth-callback` und die aktualisierten Abhängigkeiten. Im Parallelbetrieb bleiben vorhandene OSIRIS-Passwörter beim Verknüpfen erhalten. Bereits früher entfernte Passwörter werden nicht wiederhergestellt und müssen neu gesetzt werden.

## Falls etwas schief geht

Falls etwas schief geht und du auf die vorherige Version zurückgreifen musst, kannst du das Backup verwenden, das du im ersten Schritt erstellt hast. Du kannst die Datenbank wiederherstellen, indem du das Backup mit dem folgenden Befehl wiederherstellst:


```bash
mongorestore --db osiris /path/to/backup/dump/osiris
```

Falls du die Dateien wiederherstellen musst, kannst du das Backup entpacken und die Dateien in das OSIRIS-Verzeichnis kopieren. Stelle sicher, dass du den `uploads`-Ordner und den `img/users`-Ordner wiederherstellst, falls du sie gesichert hast.



