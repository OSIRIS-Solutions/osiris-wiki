# Activities

## `GET /portfolio/activities`

Returns rendered activities for the entire Portfolio.

#### Parameters

| Parameter | Type | Description |
|---|---|---|
| `apikey` | string | Portfolio API key, if configured; alternatively use `X-API-Key`. |
| `limit` | integer | Maximum list rows. A positive value enables shared pagination. |
| `offset` | integer | List rows to skip with `limit`. Defaults to `0`; negative values become `0`. |
| `type` | string | Aktivitätskategorie als technischer Code, z. B. `event`; wird zusätzlich zu den Sichtbarkeits- und Subtypfiltern angewendet. |
| `affiliated` | string | Only the literal value `true` restricts results to stored `affiliated=true`. |

Authentication, pagination, and error envelopes are described in [Portfolio API Basics](index.md). Parameters such as `json`, `filter`, `columns[]`, `full`, and `aggregate` are not supported unless listed here.

#### Example Request

```http
GET /portfolio/activities?apikey=YOUR_PORTFOLIO_API_KEY
```

#### Example Response

```json
{
  "status": 200,
  "count": 1,
  "data": [
    {
      "id": "665ef1234567890abcdef1234",
      "html": "Rendered lecture entry",
      "print": "Example A. (2026) Example publication.",
      "search": "Example A. 2026 Example publication",
      "type": "event",
      "subtype": "lecture",
      "year": 2026,
      "month": 3,
      "day": 1,
      "icon": "<i class=\"ph ph-file-text\"></i>",
      "affiliated": true
    }
  ]
}
```

The example uses illustrative values. Optional stored or rendered fields may be omitted. Response `count` is the number of returned list rows before shared pagination.

#### Returned Fields

| Field | Description |
|---|---|
| `id` | Activity ObjectID as a string (global lists only). |
| `html` | Stored `rendered.portfolio` HTML, potentially containing `**PORTAL**` placeholders. |
| `print` | Stored rendered print citation HTML. |
| `search` | Stored rendered plain citation text. |
| `type, subtype` | Stored activity category/subtype codes, not translated display labels. |
| `year, month, day` | Stored date components, where present. |
| `icon` | Stored rendered icon, potentially HTML. |
| `affiliated` | Stored affiliation flag (global lists and infrastructure activity list only). |

#### Response Behavior

Includes only Portfolio-enabled non-publication subtypes.

Hidden activities (`hide=true`) are excluded. `affiliated=true` adds an exact stored affiliation filter; other parameter values do not enable it. Rows are sorted by year, month, then day descending.

When quality workflows are enabled, `portfolio-workflow-visibility` applies: `all` imposes no extra restriction; `only-approved` requires `workflow.status=verified`; `approved-or-empty` accepts verified records or records with no workflow/status. This is a configured restriction, not a request parameter.

#### Kategorie und Detailausgabe

<!-- md:version 3.0.0 -->

Der Kategorie-Filter heißt `type`, nicht `category`. Bei `/portfolio/activities` bleiben Publikationssubtypen ausgeschlossen; `/portfolio/all-activities?type=publication` erlaubt Publikationen unter den dort freigegebenen Subtypen. `/portfolio/publications` wertet einen zusätzlichen `type`-Parameter nicht aus. Die Kontextlisten unter Personen, Einheiten, Projekten und Topics übernehmen diesen Filter nicht.

```http
GET /portfolio/activities?apikey=YOUR_PORTFOLIO_API_KEY&type=event
```

Die kompakten Listen liefern gespeicherte Darstellungstexte. Für neu gerenderte, sprachabhängige Details und Exporte siehe [gebündelte Aktivitätsdetails](activities.md#gebundelte-aktivitatsdetails).

## Gebündelte Aktivitätsdetails

<!-- md:version 3.0.0 -->

### `GET /portfolio/activities/details`

Liefert dieselbe Detailstruktur je Aktivität wie [die Einzelabfrage](activities/profile.md), einschließlich Publikationen, Exporten und aufgelösten Verknüpfungen. Der Endpunkt nutzt Cursor-Paginierung und lädt höchstens 500 Aktivitäten je Anfrage.

| Parameter | Typ | Beschreibung |
|---|---|---|
| `apikey` | string | Portfolio-Schlüssel, falls konfiguriert; alternativ `X-API-Key`. |
| `limit` | integer | Standard `100`, maximal `500`. Werte kleiner als `1` verwenden `100`; größere Werte werden auf `500` begrenzt. |
| `after` | string | MongoDB ObjectID aus `next_cursor` der vorherigen Antwort. Ohne oder mit leerem Wert beginnt die Abfrage am Anfang. |
| `lang` | string | Sprache für gerenderte Details, z. B. `de`. Für ausdrücklich lokalisierte Datenfelder erhält `all` die Sprachobjekte; siehe [Sprachwerte](../localization.md). |

```http
GET /portfolio/activities/details?apikey=YOUR_PORTFOLIO_API_KEY&lang=de&limit=500
GET /portfolio/activities/details?apikey=YOUR_PORTFOLIO_API_KEY&lang=de&limit=500&after=665ef1234567890abcdef1234
```

Illustratives, gekürztes Antwortbeispiel:

```json
{
  "status": 200,
  "count": 1,
  "limit": 500,
  "has_more": false,
  "next_cursor": null,
  "data": [
    {
      "id": "665ef1234567890abcdef1234",
      "type": "publication",
      "subtype": "article",
      "typeStr": "Publikationen",
      "subtypeStr": "Zeitschriftenartikel",
      "title": "Beispieltitel",
      "projects": []
    }
  ]
}
```

`count` zählt ausschließlich die Einträge dieser Antwort und ist keine Gesamtzahl. Sortiert wird aufsteigend nach `_id`, nicht nach Datum. Bei `has_more=true` enthält `next_cursor` die ID des letzten gelieferten Datensatzes. Für die nächste Anfrage diesen Wert als `after` senden und Sprache sowie Seitengröße beibehalten; bei `has_more=false` endet der Abruf und `next_cursor` ist `null`. Eine leere letzte Antwort enthält `count: 0` und `data: []`.

`offset`, `type`, `category`, `affiliated`, `json`, `filter` und `columns[]` werden hier nicht ausgewertet. Die gemeinsame Offset-Paginierung greift nicht. Versteckte Aktivitäten und nicht für Portfolio freigegebene Subtypen sind ausgeschlossen; die konfigurierte Workflow-Sichtbarkeit gilt wie bei den Einzelheiten. Verknüpfte Projekte benötigen `public=true`; auch verbundene Aktivitäten werden auf versteckte Datensätze, freigegebene Subtypen und Workflow-Sichtbarkeit geprüft.

Ein ungültiger, nichtleerer `after`-Wert liefert `status: 400`, `error: "WrongCall"`, `msg: "Invalid activity cursor"`. Ein syntaktisch gültiger Cursor muss keinem vorhandenen Datensatz entsprechen; ausgewählt werden IDs größer als dieser Wert.
