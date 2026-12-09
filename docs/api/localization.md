---
tags:
    - API
    - Mehrsprachigkeit
---

# Lokalisierte API-Felder

<!-- md:version 3.0.0 -->

Ausgewählte Inhalte können als Sprachobjekte gespeichert sein. Die folgenden Regeln gelten für ausdrücklich umgestellte Endpunkte und Felder; sie sind keine globale Umwandlung aller API-Antworten.

## Parameter und Rückgabetypen

| Parameter | Verhalten |
|---|---|
| `lang=de` (oder eine andere konfigurierte Inhaltssprache) | Liefert für ein umgestelltes Feld einen einzelnen Text. Fehlende oder leere Übersetzungen fallen auf `OSIRIS_BASE_LANGUAGE` zurück. Fehlt auch dort ein Wert, ist das Ergebnis `""`. |
| `lang=all` | Erhält alle gespeicherten Sprachwerte als Objekt, beispielsweise `{"en":"Research","de":"Forschung"}`. Fehlende Sprachen werden nicht ergänzt. |
| Ohne `lang` | Verwendet die aktuelle Sprache aus Sprach-Cookie, Benutzerprofil oder `Accept-Language`, soweit unterstützt. |
| Unbekannter Sprachcode | Fällt auf die Basissprache zurück. |

Ein noch als einfacher Text gespeicherter Wert bleibt auch bei `lang=all` ein Text. Clients müssen deshalb bei umgestellten Feldern sowohl Texte als auch Sprachobjekte verarbeiten können. `lang=all` erzeugt keine Übersetzungen und wandelt keine separaten Alt-Felder wie `title_de` automatisch um.

```http
GET /api/users/alex.example?apikey=YOUR_API_KEY&lang=all&columns[]=position
GET /portfolio/projects?apikey=YOUR_PORTFOLIO_API_KEY&lang=de
```

Beispiel für dasselbe Feld, jeweils innerhalb eines Datensatzes:

```json
{"position": "Forschende"}
```

```json
{"position": {"en": "Researcher", "de": "Forschende"}}
```

## Umgestellte Ausgaben

| Endpunkt bzw. Kontext | Lokalisierte Felder |
|---|---|
| `/api/users` | `position` in der normalen Ausgabe; mit `full` zusätzlich `research_profile`, `biography`, `education` und die Einträge von `research`. Eine explizite Spaltenauswahl kann gespeicherte Werte ausgeben. |
| `/api/users/{id}` | `position`, `research_profile`, `biography`, `education`, Einträge von `research`, soweit vorhanden bzw. ausgewählt. |
| `/api/user-units/{id}` | `units[].name`. |
| `/api/projects-by-funding-number` | `name`, `title`. |
| `/portfolio/persons` und Personen in Teamlisten | `position`. |
| `/portfolio/person/{id}` | `position`, `research_profile`, `biography`, `education`, Einträge von `research`; in `depts` die Felder `name` und `unit`. |
| `/portfolio/units`, `/portfolio/unit/{id}` | `name`, `description`, soweit enthalten; auch Namen/Beschreibungen in `parent_details` und `children`. Der aufgelöste Einheitentyp verwendet `name` und `head`. |
| `/portfolio/unit/{id}/research` und `research` im Einheitenprofil | `title`, `subtitle`, `info`. |
| `/portfolio/projects` | `name`, `title`. |
| `/portfolio/{unit|person|topic}/{id}/projects` | `name`, `title`, `abstract`, soweit projiziert. |
| `/portfolio/activity/{id}` und `/portfolio/activities/details` | Namen in `depts`; `projects[].name` und `projects[].title`; Namen und Untertitel verknüpfter Infrastrukturen. |
| `/portfolio/infrastructures`, `/portfolio/infrastructure/{id}` | `name`, `subtitle`, `description`, soweit enthalten. |
| `/portfolio/person/{id}/infrastructures` | `name`. |
| `/portfolio/news/{id}` | `position` verknüpfter Personen; `name`, `title`, `abstract` verknüpfter Projekte sowie `name`, `subtitle` verknüpfter Infrastrukturen, soweit enthalten. |

## Grenzen und abweichende Formate

- Aktivitätsdetails rendern `title`, `typeStr`, `subtypeStr`, `print`, `bibtex` und `ris` weiterhin als Texte. `lang=de` steuert den gemeinsamen Detailrenderer; ohne Parameter erhält er `en`. Die Typ-/Subtypbezeichnungen unterstützen im aktuellen Renderer die getrennten englischen und deutschen Namen. `lang=all` macht daraus keine Sprachobjekte.
- Die kompakten Aktivitätslisten liefern gespeichertes `rendered.*`; `lang` rendert diese Felder nicht neu. `type` und `subtype` bleiben technische Codes.
- `/portfolio/project/{id}` und die eingebetteten Projekte im Personenprofil lösen Projektnamen und -titel weiterhin ausdrücklich auf Englisch auf. Das Projektprofil verwendet daneben separate deutsche Textfelder. Die Sprachobjekte der gemeinsamen Aktivitätsdetails gelten hier nicht pauschal.
- News-Originale verwenden weiter `title`/`title_de`, `teaser`/`teaser_de` und in Details `content`/`content_de`. Kanal-Texte und Kanal-Namen enthalten stets `en`/`de`-Objekte, unabhängig von `lang`. Siehe [News](portfolio/news.md).
- Generische Suchabfragen und rohe Projektexporte werden durch `lang=all` nicht automatisch umgestellt. Filter arbeiten auf gespeicherten Feldpfaden; bei Sprachobjekten muss die gewünschte Sprache gegebenenfalls ausdrücklich als Pfad gewählt werden.
