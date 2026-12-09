# Dokumentationsabgleich OSIRIS 3.0

Stand: 1. Dezember 2026. Grundlage: erster Versionsabschnitt in `../osiris/news.md`, bestehendes Wiki und lesender Abgleich mit dem lokalen OSIRIS-Code. Ergänzungen sind auf Deutsch verfasst. Die vorhandenen Änderungen an `docs/users/index.md` und `docs/users/index.en.md` wurden nicht bearbeitet.

## 1. Geklärte Punkte und verbleibende Arbeiten

- **Zusätzliche Sprachen:** Portugiesisch und Ukrainisch sind bestätigt. Ihre Ergänzung in den News ist vorbereitet.
- **Bezeichnung:** Die deutsche Oberfläche soll einheitlich „Kanäle“ verwenden. Wiki-Texte sind angepasst; Sprachtexte und Rechtebeschriftungen im OSIRIS-Patch vorbereitet. Technische Schlüssel und API-Feldnamen bleiben unverändert.
- **Deadline-Zielgruppen:** Geklärt: `Settings.php` ergänzt `user` für jede angemeldete Person. Der Standard `['user']` bedeutet daher alle. Die Dokumentation ist entsprechend erläutert; keine Funktionsänderung erforderlich.
- **Google-Scholar-API:** Die Abschaltung ist beabsichtigt. Die Route ist bereits auskommentiert; die ausdrückliche Ergänzung der News ist vorbereitet.
- **Screenshot-Austausch:** Bestätigt. Insbesondere die bisherigen Abbildungen zu Projektphasen und Formularen sollen ersetzt werden. Die folgende Liste dient als Aufnahmeplan; neue Screenshots stehen noch aus.

**Noch auszuführen:** Den geprüften Patch `osiris-3.0-kanaele.patch` im OSIRIS-Projekt anwenden. Dieser Chat hat dort keinen Schreibzugriff; der Schreibversuch wurde durch die Freigabeeinstellungen abgelehnt. Der Patch enthält `news.md`, `lang/de/news.php`, `lang/de/admin.php` und `roles.json`. PHP-Syntax und Anwendbarkeit sind geprüft.

## 2. Empfohlene Screenshots

Screenshots möglichst mit Beispieldaten aufnehmen. Bei Vergleichen denselben Datensatz und dieselbe Sprache verwenden.

| Priorität | Aufnahme | Was erkennbar sein sollte |
| --- | --- | --- |
| Hoch | Neuigkeit erstellen | Originaltexte, Kanalauswahl und interne Verwendung. |
| Hoch | Redaktion | Übersicht der offenen Vorgänge und Editor einer Kanalfassung mit Status und Freigabeaktionen. |
| Hoch | Autorenprüfung | Eingereichte Fassungen mit Freigabe und Änderungsanfrage. |
| Hoch | Ressourcen-Hub | Dieselben Karten einmal als Kartenansicht und einmal auf der Image-Map mit geöffnetem Hotspot. |
| Hoch | Dokumentenbibliothek | Karten, kombinierte Kategorie-/Dateityp-/Schlagwortfilter und Dateiaktionen. |
| Hoch | Gemeinsamer Formular-Builder | Systemfelder, eigenes Feld, Layoutbaustein und Vorschau; ein aktuelles Projektformular ersetzt die bisherige Feldauswahl-Abbildung. |
| Hoch | Mehrsprachige Eingabe | Sprachumschalter an einem Formular mit englischer Ausgangssprache und deutscher Übersetzung. |
| Hoch | Profil: Zugehörigkeiten | Aktuelle, zukünftige und vergangene Zuordnungen sowie Zeitleiste mit getrennten Mitgliedschaftszeiträumen. |
| Hoch | Anmeldung und SSO | Login mit beiden Anmeldewegen; Account-Verknüpfung und abschließende Bestätigung. |
| Mittel | Personenübersicht | Aktive Filter, Zurücksetzen und eingeblendeter Funktionsaccount mit Badge. |
| Mittel | Profil: Kontakt und Vorschau | Kontakt-Button mit weiteren Kontaktwegen; Menü „Weitere Optionen“ und Vorschau beenden. |
| Mittel | Projektpersonen | Person mit Rolle und Organisationseinheiten; über das Uhr-Symbol eingeblendeter Mitgliedschaftszeitraum. |
| Mittel | Frühere Antragsphase | Auswahl „Frühere Phase bearbeiten“ und Hinweis, dass der aktuelle Status erhalten bleibt. |
| Mittel | Event anlegen und einladen | Neues Formular mit „Ich nehme teil“; Einladungsdialog und empfangene Inbox-Nachricht. |
| Mittel | Deadlines und Infrastrukturen | Aktuelle Formulare und Detailansichten mit konfigurierten Feldern; Deadline mit Kalenderaktion. |
| Mittel | Lange Beschreibung | Derselbe Text eingeklappt und nach „Mehr anzeigen“, möglichst mit einem Bild. |
| Ergänzend | News-Bericht | Auswahl von Kanal, Zeitraum, Sprache und HTML-/Word-Format. |
| Ergänzend | Image-Map verwalten | Karte auswählen, Hotspot positionieren und Positionen speichern. |
| Ergänzend | Dokument ersetzen | Bestehendes Dokument mit Metadaten und Dialog „Datei ersetzen“. |
| Ergänzend | Sprachen verwalten | Aktivierte Sprachen und Suche/Bearbeitung einer institutionellen Überschreibung. |
| Ergänzend | Eigenes Textfeld konvertieren | Mehrsprachige Konfiguration und gesonderte Bestätigung der dauerhaften Konvertierung. |

## Abgleich der Feature-Blöcke

| Feature-Block aus den News | Ergebnis / Dokumentation |
| --- | --- |
| Mehrsprachigkeit der Oberfläche und institutionelle Beschriftungen | Neu: [Sprachen verwalten](docs/admins/settings/languages.md). |
| Mehrsprachige Inhalte, Profile und Organisationseinheiten | Ergänzt: [Profil](docs/users/profile/start.md), [Einheiten bearbeiten](docs/users/units/edit_units.md), [Inhalte erstellen](docs/users/content/create_content.md). |
| Mehrsprachige eigene Datenfelder | Ergänzt: [Benutzerdefinierte Felder](docs/admins/custom_data/custom-fields.md), einschließlich gesonderter Konvertierung. |
| Gemeinsamer Formular-Builder | Neu: [Formulare konfigurieren](docs/admins/content/forms.md); bestehende Aktivitäts-, Projekt- und Infrastruktur-Anleitungen angepasst. |
| Initiativen und Objectives | Bereits ausreichend dokumentiert: [Nutzung](docs/users/initiatives/index.md), [Administration](docs/admins/content/initiatives.md), [OSIRIS-API](docs/api/initiatives.md), [Portfolio-API](docs/api/portfolio/initiatives.md). Nur veraltete Verfügbarkeitseinschränkungen in deutschen Einleitungen bereinigt. |
| Redaktioneller Workflow | Neu: [Nutzung und Export](docs/users/news.md), [Einrichtung und Rechte](docs/admins/settings/news.md). |
| Anmeldung mit Single Sign-On | Ergänzt: [Technische Einrichtung](docs/technical/user-management/oauth2.md), [Authentifizierung verwalten](docs/admins/user_roles/manage_authentication.md); neu: [Anmeldung und Account](docs/users/account.md). |
| Überarbeiteter Anmeldebereich und Portfolio-Einstieg | In der Account-Anleitung berücksichtigt; Gestaltungsdetails benötigen keine eigene Anleitung. |
| Ressourcen-Hub | Neu: [Nutzung](docs/users/resource-hub.md), [Konfiguration](docs/admins/settings/resource-hub.md). |
| Zentrale Dokumentenbibliothek | Neu: [Nutzung](docs/users/documents.md), [Verwaltung und Rechte](docs/admins/settings/documents.md). |
| Projekte und Anträge: Formulare, Sprachen und Personen | Ergänzt: [Konfiguration](docs/admins/content/projects.md), [Erfassen](docs/users/projects/new_project.md). |
| Frühere Antragsphasen korrigieren | Ergänzt: [Anträge verwalten](docs/users/projects/manage_projects.md). |
| Vorbereitete Draftphase | Kein nutzbarer Freigabeprozess vorhanden; daher keine Anleitung für einen solchen Ablauf ergänzt. |
| Events: gemeinsame Formulare und direkte Teilnahme | Ergänzt: [Events](docs/users/events.md); neu: [Formularkonfiguration](docs/admins/content/events.md). |
| Events: Personen einladen | Bereits ausreichend dokumentiert; bestehende Anleitung beibehalten. |
| Deadlines | Neu: [Nutzung](docs/users/deadlines.md) und [Konfiguration](docs/admins/content/deadlines.md). |
| Infrastrukturen | Bestehende [Admin-](docs/admins/content/infrastructures.md) und [Nutzeranleitung](docs/users/infrastructures/index.md) aktualisiert. |
| Profil: Zugehörigkeiten | Ergänzt: [Profil](docs/users/profile/start.md). |
| Funktionsaccounts | Ergänzt: [Kennzeichnung und Folgen](docs/admins/user_roles/persons.md), [Personenübersicht](docs/users/people/index.md). |
| Kontakt-Button | Ergänzt: [Administration](docs/admins/user_roles/persons.md) und [Profil](docs/users/profile/start.md). |
| Profilvorschau | Ergänzt: [Profil](docs/users/profile/start.md), einschließlich unveränderter Account-Berechtigungen. |
| Personenübersicht: gespeicherte Ansicht und Vorschaubilder | Ergänzt: [Personenübersicht](docs/users/people/index.md); technische Thumbnail-Erzeugung benötigt keine Bedienungsanleitung. |
| Formatierte Beschreibungstexte | Vorschau/Umschalter bei [Inhalten](docs/users/content/create_content.md), Events, Einheiten und Infrastrukturen erklärt. Technische HTML-Bereinigung erfordert keine eigene Nutzeraktion. |
| Dokumentationslinks zum Wiki | Keine eigene Bedienungsanleitung nötig: Links öffnen die sprachabhängige Wiki-Hilfe; entfernte interne Dokumentation wird nicht erneut beschrieben. |
| OSIRIS- und Portfolio-API: Initiativen/Objectives | Bereits ausreichend dokumentiert; übersprungen. |
| Lokalisierte API-Felder | Neu: [Sprachwerte und Grenzen](docs/api/localization.md); einschlägige API-Seiten ergänzt. |
| Portfolio-Aktivitäten: Kategorie und Sammeldetails | Ergänzt: [Aktivitätslisten und Cursor-Paginierung](docs/api/portfolio/activities.md). |
| OpenAlex-Hintergrundjob | Bereits ausreichend dokumentiert: [Forschungsspektrum](docs/technical/research-spectrum.md), einschließlich API-Key und Fehlerwiederholung. |
| Google-Scholar-Import deaktiviert | Hinweise bei [Importen](docs/users/content/create_content.md), [Funktionen](docs/admins/settings/functions.md) und technischer API-Dokumentation. Auch die im Code deaktivierte Route `/api/google` ist als nicht verfügbar gekennzeichnet. |
| Aktivitätstypen kopieren | Ergänzt: [Aktivitätskonfiguration](docs/admins/content/activities.md). |
| Neue Standardmodule und Projektmodule | Im gemeinsamen Builder sowie den kontextspezifischen Konfigurationsseiten beschrieben. Keine eigene Bedienungsanleitung je technischem Modul. |
| Kommandozeilenmigration, Standardformulare und Sprachmigration | Ergänzt: [Upgrade](docs/technical/update.md), einschließlich CLI-PHP und Composer-Abhängigkeiten. |
| Weitere technische und gestalterische Änderungen | Indizes, Illustrationen, Fehlerseiten und Markenhinweise erzeugen keinen neuen Nutzerablauf; keine zusätzliche Anleitung. |
| Fehlerbehebungen | Keine eigenständigen neuen Funktionen; korrekter aktueller Ablauf statt Fehlerhistorie dokumentiert. |

## Prüfung

Navigation für neue Seiten ergänzt. Der MkDocs-Build ist erfolgreich. Alle relativen Markdown-Linkziele in neuen und geänderten Dateien sind vorhanden; `git diff --check` ist ohne Befund. Der Gesamtbuild meldet weiterhin bestehende fehlende Links/Bilder auf anderen Seiten sowie Metadatenhinweise. Der OSIRIS-Quellcode wurde nicht verändert; die bestätigten Änderungen liegen als geprüfter Patch vor.
