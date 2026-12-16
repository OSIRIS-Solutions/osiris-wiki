## Breaking Changes in der Portfolio-API v3.0

Diese Übersicht beschreibt die beim Vergleich von OSIRIS 2.1.6 und 3.0.0 beobachteten Änderungen. Alle Endpunkte sind relativ zu `/portfolio` angegeben.

| Endpunkt | Bisheriges Feld oder Format | Ab OSIRIS 3.0 |
| --- | --- | --- |
| Mehrere Endpunkte, z. B. `/units`, `/persons`, `/infrastructures` | Separate Sprachfelder wie `name_de`, `position_de` und `subtitle_de` | Wo separate Sprachfelder entfallen, steht der lokalisierte Wert im Basisfeld, z. B. `name`. Die gewünschte Sprache mit `?lang=de` oder `?lang=en` anfordern. Bei fehlender Übersetzung greift zuerst die konfigurierte Basissprache (standardmäßig Englisch). |
| `/person/:id` | `biography`, `research_profile` und Einträge in `research[]` als Sprachobjekte | Dieselben Felder liefern direkt lokalisierte Strings. |
| `/person/:id` | `depts[].name_en` / `name_de` und `depts[].unit_en` / `unit_de` | `depts[].name` und `depts[].unit` als lokalisierte Strings. |
| `/activity/:id`, `/infrastructure/:id` | `depts[Einheiten-ID]` bzw. `persons[].depts[Einheiten-ID]` als Sprachobjekte | Der Wert pro Einheiten-ID ist ein lokalisierter String. |
| Projektantworten, auch eingebettete Projekte | `funding_organization` konnte unbeabsichtigt eine MongoDB-Object-ID enthalten | Die Ausgabe löst verknüpfte Förderorganisationen konsistent zu ihren Namen auf. Mehrere Namen werden als kommaseparierter String ausgegeben. Das Feld als Anzeigetext verwenden, nicht als ID. Bei nicht auflösbaren Referenzen kann ein gespeicherter String als Rückfallwert erhalten bleiben. |
| `/unit/:id/collaborators-map`, `/topic/:id/collaborators-map` | `_id` als Objekt | `_id` als String. |
| `/infrastructures`, `/infrastructure/:id` | `_id` zusätzlich zu `id` | `_id` entfällt. Für Portfolio-Links und Zuordnungen `id` verwenden. Als Referenz wird die MongoDB-ID jetzt als String in `osiris_id` ausgegeben. |

### Feldausgabe über den Formbuilder

Welche konfigurierbaren Felder die API ausgibt, richtet sich nach dem jeweiligen Formular und der Freigabe für Portfolio:

| Entität | Betroffene Endpunkte | Maßgebliche Konfiguration |
| --- | --- | --- |
| Projekte | `/projects`, `/project/:id` | Projektformular des jeweiligen Projekttyps |
| Infrastrukturen | `/infrastructures`, `/infrastructure/:id` | Infrastrukturformular |
| Events | `/events` bzw. `/conferences` | Eventformular; beide Pfade verwenden dieselbe Route |

Felder können nach dem Upgrade in der Antwort fehlen, obwohl die Werte weiterhin gespeichert sind. So wurden z.B. `acronym` und `university` nicht aus der Projekt-API entfernt. Sie sind im Standard-Projektformular nicht enthalten. Benötigt eine Integration diese Felder, müssen sie im Formular des betreffenden Projekttyps enthalten und für Portfolio freigegeben sein.

Feste API-Felder wie `id` und Datumsfelder bleiben von dieser Formularfilterung unberührt.