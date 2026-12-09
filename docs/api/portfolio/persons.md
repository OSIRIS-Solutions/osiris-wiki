# Persons

## `GET /portfolio/persons`

Returns a compact list of visible persons.

#### Parameters

| Parameter | Type | Description |
|---|---|---|
| `apikey` | string | Portfolio API key, if configured; alternatively use `X-API-Key`. |
| `limit` | integer | Maximum list rows. A positive value enables shared pagination. |
| `offset` | integer | List rows to skip with `limit`. Defaults to `0`; negative values become `0`. |

Authentication, pagination, and error envelopes are described in [Portfolio API Basics](index.md). Parameters such as `json`, `filter`, `columns[]`, `full`, and `aggregate` are not supported unless listed here.

#### Example Request

```http
GET /portfolio/persons?apikey=YOUR_PORTFOLIO_API_KEY
```

#### Example Response

```json
{
  "status": 200,
  "count": 1,
  "data": [
    {
      "id": "665ef1234567890abcdef1234",
      "displayname": "Alex Example",
      "academic_title": "Dr.",
      "position": "Researcher",
      "is_active": true
    }
  ]
}
```

The example uses illustrative values. Optional stored or rendered fields may be omitted. Response `count` is the number of returned list rows before shared pagination.

#### Returned Fields

| Field | Description |
|---|---|
| `id` | Person MongoDB ObjectID as string. |
| `displayname, academic_title` | Stored display name and academic title. |
| `position` | Position als Text in der angefragten Sprache oder mit `lang=all` als gespeichertes Sprachobjekt. `position_de` wird von dieser Liste nicht projiziert. |
| `depts` | Legacy stored department references, if present; not resolved from current unit memberships. |
| `is_active` | Stored active flag, if present. |

#### Response Behavior

Personen mit `hide=true` oder `is_functional=true` sind ausgeschlossen; inaktive Personen bleiben enthalten. Die Sortierung erfolgt aufsteigend nach `last`. Kontaktdaten und Bild-URLs sind nicht Teil dieser Liste.

#### Related Endpoints

- [Person Details](persons/profile.md)
- [Person Activities](persons/activities.md)
- [Person All Activities](persons/all-activities.md)
- [Person Images](persons/images.md)
- [Person Infrastructures](persons/infrastructures.md)
- [Person Projects](persons/projects.md)
- [Person Publications](persons/publications.md)
- [Person Spectrum](persons/spectrum.md)
- [Person Teaching](persons/teaching.md)

#### Sprachwerte und Funktionsaccounts

<!-- md:version 3.0.0 -->

`lang` wählt die Inhaltssprache für `position`; `lang=all` erhält vorhandene Sprachobjekte. Siehe [lokalisierte API-Felder](../localization.md). Funktionsaccounts können hier nicht über `include_functional` eingeblendet werden. Sie fehlen auch im Portfolio-Suchindex, in Personenbildern und Teamlisten sowie bei den entsprechend gefilterten Personenzahlen. Ein eigenes Portfolio-Profil und die personenbezogenen Beziehungsendpunkte liefern für sie `404` mit `Person not found`.
