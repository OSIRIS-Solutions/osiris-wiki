# News Details

## `GET /portfolio/news/{id}`

Liefert eine für Portfolio freigegebene Neuigkeit mit Original- und/oder Kanal-Texten, gemeinsamen Verknüpfungen und optionaler hervorgehobener Karte.

#### Parameters

| Parameter | Type | Description |
|---|---|---|
| `id (path)` | string | News MongoDB ObjectID. |
| `apikey` | string | Portfolio API key, if configured; alternatively use `X-API-Key`. |
| `limit` | integer | Maximum list rows. Do not paginate this object response. |
| `offset` | integer | List rows to skip with `limit`. Defaults to `0`; negative values become `0`. |

Authentication, pagination, and error envelopes are described in [Portfolio API Basics](../index.md). Parameters such as `json`, `filter`, `columns[]`, `full`, and `aggregate` are not supported unless listed here.

#### Example Request

```http
GET /portfolio/news/665ef1234567890abcdef1234?apikey=YOUR_PORTFOLIO_API_KEY
```

#### Example Response

```json
{
  "status": 200,
  "count": 16,
  "data": {
    "id": "665ef1234567890abcdef1234",
    "title": "Example research news",
    "title_de": null,
    "teaser": "Example summary",
    "teaser_de": null,
    "date": "2026-09-01",
    "content": "Example article content",
    "content_de": null,
    "image": null,
    "activities": [],
    "persons": [],
    "projects": [],
    "infrastructures": [],
    "topics": [],
    "events": [],
    "featured": null,
    "outlets": []
  }
}
```

The example uses illustrative values; the object is abbreviated. Optional stored or rendered fields may be omitted. For detail objects, response `count` usually counts top-level fields; see the basics.

#### Returned Fields

| Field | Description |
|---|---|
| `id` | News MongoDB ObjectID as string. |
| `title, title_de, teaser, teaser_de` | Optionale Originaltexte; fehlen bei deaktivierter Originalausgabe. |
| `date` | Stored news date. |
| `content, content_de` | Optionale Originalbeiträge im bisherigen EN/DE-Format; fehlen bei deaktivierter Originalausgabe. |
| `image` | Gemeinsames gespeichertes Titelbild; der Wert/Pfad wird hier nicht in eine absolute URL umgewandelt. |
| `outlets` | Freigegebene Fassungen wie in der Liste, zusätzlich mit `content` als EN/DE-Sprachobjekt, sofern für den Kanal konfiguriert. |
| `topics` | Stored topic references, not expanded by this handler. |
| `activities` | Resolved non-hidden activities with string `id`, rendered `icon`, `type`, `subtype`, `html`, `title`, `subtitle`, and `print`. |
| `persons` | Sichtbare Personen ohne Funktionsaccounts mit `id`, `displayname`, `academic_title` und lokalisierter `position`; `_id` bleibt erhalten. |
| `projects` | Resolved public projects with `id`, `name`, `title`, `acronym`, `start_date`, `end_date`, and `type`; `_id` is retained. |
| `infrastructures` | Resolved public infrastructures with `id`, `name`, `subtitle`, and `type`; `_id` is retained. The returned `id` is the MongoDB ID, unlike the stored identifier used by infrastructure endpoints. |
| `events` | Resolved public events with `id`, `title`, `title_full`, `start`, `end`, `location`, and `country`; `_id` is retained. |
| `featured` | Resolved card `{id,type,type_label,icon,title,subtitle,text}`, or null. It represents a linked activity, person, project, infrastructure, or event. |

#### Response Behavior

Es gelten die [Freigaberegeln für Original und Kanäle](../news.md#freigaberegeln-und-parameter). Anders als die Liste verlangt die Detailroute kein `date <= heute`; ausgabefähige zukünftige Neuigkeiten bleiben über ihre ID abrufbar. Bei deaktiviertem Feature `news` wird erfolgreich `data: []` statt eines Detailobjekts geliefert.

Unresolved/hidden linked entities are skipped, and public visibility is checked for linked projects/infrastructures/events. Linked activities do not receive a subtype/workflow restriction. A resolved featured entity is removed from its normal related list and shown only as the featured card. The card uses translated labels/text and an icon; if its title cannot be resolved, `featured` becomes null. Because infrastructure links return MongoDB IDs but featured references use stored IDs in some data, an infrastructure featured card may fail to resolve.

#### Errors

Fehlende, rein interne oder ohne freigegebene Ausgabe verbleibende Neuigkeiten liefern bei aktiviertem Feature `404 DataNotFound` mit `msg: "News not found"`.

#### Kanal-Inhalte und gemeinsame Verknüpfungen

<!-- md:version 3.0.0 -->

Die Kanal-Objekte enthalten nur die konfigurierten Textfelder. Bei `format=html` wird `content.en` beziehungsweise `content.de` vor der Ausgabe auf unterstütztes HTML bereinigt. Titel und Teaser sind ebenfalls EN/DE-Sprachobjekte. Beispiel eines gekürzten Detailausschnitts:

```json
{
  "outlets": [
    {
      "id": "example-website",
      "name": {"en": "Website", "de": "Webseite"},
      "format": "html",
      "title": {"en": "Research news", "de": "Forschungsnachricht"},
      "content": {"en": "<p>Article</p>", "de": "<p>Beitrag</p>"}
    }
  ]
}
```

Bild, Personen, Aktivitäten, Projekte, Infrastrukturen, Topics, Events und `featured` gehören zur Neuigkeit insgesamt und werden nicht pro Kanal wiederholt. Verknüpfte Personen schließen Funktionsaccounts aus; ihre `position` sowie ausgewählte Texte verknüpfter Projekte und Infrastrukturen folgen den [Regeln für lokalisierte API-Felder](../../localization.md).

Auch diese Route bietet keine Parameter `outlet`, `outlet_id` oder `original`. `lang` wählt keine Kanal-Fassung aus und reduziert deren EN/DE-Sprachobjekte nicht auf einen einzelnen Text. `limit` und `offset` paginieren keine verschachtelten Kanäle oder Verknüpfungen. Ein `original`-Objekt wird nicht ausgegeben; die Originaltexte bleiben optionale Felder auf oberster Ebene.
