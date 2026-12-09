# News

## `GET /portfolio/news`

Liefert für Portfolio freigegebene Neuigkeiten mit Datum bis einschließlich heute.

#### Parameters

| Parameter | Type | Description |
|---|---|---|
| `apikey` | string | Portfolio API key, if configured; alternatively use `X-API-Key`. |
| `limit` | integer | Maximum list rows. A positive value enables shared pagination. |
| `offset` | integer | List rows to skip with `limit`. Defaults to `0`; negative values become `0`. |

Authentication, pagination, and error envelopes are described in [Portfolio API Basics](index.md). Parameters such as `json`, `filter`, `columns[]`, `full`, and `aggregate` are not supported unless listed here.

#### Example Request

```http
GET /portfolio/news?apikey=YOUR_PORTFOLIO_API_KEY
```

#### Example Response

```json
{
  "status": 200,
  "count": 1,
  "data": [
    {
      "id": "665ef1234567890abcdef1234",
      "title": "Example research news",
      "title_de": null,
      "teaser": "Example summary",
      "teaser_de": null,
      "date": "2026-09-01",
      "outlets": []
    }
  ]
}
```

The example uses illustrative values. Optional stored or rendered fields may be omitted. Response `count` is the number of returned list rows before shared pagination.

#### Returned Fields

| Field | Description |
|---|---|
| `id` | News MongoDB ObjectID as string. |
| `title, title_de, teaser, teaser_de` | Optionale Originaltexte im bisherigen EN/DE-Format. Fehlen, wenn die Originalausgabe deaktiviert ist. |
| `date` | Gespeichertes Datum der Neuigkeit. |
| `outlets` | Liste freigegebener Kanal-Fassungen; leer, wenn nur das Original ausgegeben wird. Siehe unten. |

#### Response Behavior

Die Liste verlangt `date <= heute`, sortiert absteigend nach Datum und berücksichtigt die unten beschriebenen Freigaben. Bei deaktiviertem Feature `news` folgt eine erfolgreiche leere Liste. Vollständige Beiträge und gemeinsame Verknüpfungen stehen in den [News-Details](news/profile.md).

#### Original und Kanäle

<!-- md:version 3.0.0 -->

Die API liefert pro Neuigkeit einen Eintrag mit derselben `id`, auch wenn mehrere Fassungen freigegeben sind. Das Original bleibt in den optionalen Feldern `title`, `title_de`, `teaser` und `teaser_de` auf oberster Ebene. Ein eigenes `original`-Objekt gibt es nicht.

`outlets[]` enthält je freigegebener Fassung:

| Feld | Inhalt |
|---|---|
| `id` | Stabile Kanal-Kennung; nicht die ID der Neuigkeit. |
| `name` | Kanal-Name als `{"en":"…","de":"…"}`. |
| `format` | `plain` oder `html`. |
| `title`, `teaser` | EN/DE-Sprachobjekte, sofern das jeweilige Feld für diesen Kanal konfiguriert ist. |

`content` wird in der Liste weder für das Original noch für Kanäle ausgegeben. Ein nur für `content` konfigurierter Kanal kann hier daher ohne Titel und Teaser erscheinen. Die Namen und Texte der Kanäle bleiben unabhängig von `lang` EN/DE-Objekte; `lang=all` ist dafür nicht erforderlich.

Beispiel eines Eintrags mit freigegebenem Kanal und deaktivierter Originalausgabe:

```json
{
  "id": "665ef1234567890abcdef1234",
  "date": "2026-09-01",
  "outlets": [
    {
      "id": "example-website",
      "name": {"en": "Website", "de": "Webseite"},
      "format": "html",
      "title": {"en": "Research news", "de": "Forschungsnachricht"},
      "teaser": {"en": "Summary", "de": "Zusammenfassung"}
    }
  ]
}
```

#### Freigaberegeln und Parameter

<!-- md:version 3.0.0 -->

- `internal_only=true` verhindert jede Ausgabe, auch bei freigegebenen Kanal-Fassungen.
- Das Original wird nur ausgegeben, wenn `original_portfolio` konfiguriert ist und entweder `publication_mode=outlets` oder die bisherige `visibility=public` vorliegt. Die Standardkonfiguration erhält die Ausgabe bisheriger öffentlicher Originale.
- Für eine Kanal-Fassung muss der Kanal `portfolio=true` haben, eine Fassung gespeichert sein und die zugehörige Anfrage den Status `approved` oder `released` besitzen. Entwürfe, ausstehende Prüfungen und abgelehnte Anfragen erscheinen nicht.
- Das Deaktivieren eines Kanals für neue Anfragen (`active=false`) zieht bereits freigegebene Fassungen nicht zurück; `portfolio=false` unterbindet ihre Ausgabe.
- Ohne ausgabefähiges Original und ohne ausgabefähige Kanal-Fassung wird der Eintrag ausgelassen. Redaktionelle Rückmeldungen, Prüfstände und Historien werden nicht veröffentlicht.

Die Route bietet keine neuen Parameter zur Auswahl einer Fassung: `outlet`, `outlet_id` und `original` werden nicht ausgewertet. Die Auswahl erfolgt über die Konfiguration. Unterstützt sind weiterhin `apikey` beziehungsweise `X-API-Key` sowie die gemeinsame Paginierung über `limit` und `offset`. Diese paginiert Neuigkeiten, nicht deren Kanäle. Die für den redaktionellen Export angebotenen Kanal-, Zeitraum- und Sprachfilter sind keine Parameter dieser GET-Route.

Dieselbe Ausgabe für Kurzfassungen wird auch in verknüpften `news`-Listen von Portfolio-Detailseiten verwendet.
