# Organisationsstrukturen in OSIRIS

Forschungsbereiche, Organisationseinheiten und Initiativen beantworten unterschiedliche Fragen: **Zu welchem Thema forschen wir? Wie ist unser Institut aufgebaut? Und welche gemeinsamen Vorhaben verfolgen wir?** Die drei Strukturen können nebeneinander verwendet werden.

## Welches Modell passt zu eurem Institut?

Was bedeutet „Forschungsbereich“ bei euch? Sind einem Forschungsbereich Arbeitsgruppen fest untergeordnet? Oder beschreibt er ein Thema, an dem mehrere Gruppen oder einzelne Personen arbeiten?

[![Drei Organisationsmodelle mit je zwölf Personen. Graue Linien zeigen die Hierarchie, Türkis steht für Klima, Orange für Biodiversität.](../assets/images/organisation-de.svg)](../assets/images/organisation-de.svg)

- **A – Hierarchie.** Eure Forschungsbereiche übernehmen die Funktion von Abteilungen. Legt sie und die zugehörigen Arbeitsgruppen als **Organisationseinheiten** an. So müsst ihr dieselbe Struktur nur einmal pflegen.
- **B – Matrixorganisation.** Die Spalten zeigen, zu welcher Abteilung die Arbeitsgruppen gehören. Die Zeilen zeigen, welche Gruppen über Abteilungsgrenzen hinweg am selben Thema arbeiten. AG 1 und AG 3 forschen zum Klima, AG 2 und AG 4 zur Biodiversität. In OSIRIS legt ihr Abteilungen und Arbeitsgruppen als **Organisationseinheiten** an und verknüpft jede Arbeitsgruppe mit einem oder mehreren **Forschungsbereichen**.
- **C – Themenorientierung.** Ihr ordnet Personen direkt einem oder mehreren Themen zu. Wenn ihr keine festen Gruppen abbilden möchtet, genügen **Forschungsbereiche**.

**Initiativen** könnt ihr in allen drei Modellen ergänzen, etwa wenn mehrere Forschende gemeinsam einen regionalen Klimaatlas erstellen und ihr die Ergebnisse dieses Vorhabens dokumentieren möchtet.

!!! info "Initiativen ab Version 3.0.0"
    Initiativen und ihre optionalen Objectives stehen ab OSIRIS **3.0.0** zur Verfügung. In der Beta können Darstellung und Bedienung noch angepasst werden. Forschungsbereiche und Organisationseinheiten gibt es bereits in früheren Versionen.

## 1. Forschungsbereiche: thematische Querschnitte

Forschungsbereiche (`topics`, auf Englisch häufig *Research areas*) beschreiben die Themen, zu denen ein Institut arbeitet. Sie liegen quer zur Organisationsstruktur: Personen aus mehreren Abteilungen können demselben Forschungsbereich angehören. Ein Inhalt kann mehrere Forschungsbereiche haben.

Die Zuordnung wird ausdrücklich gepflegt, etwa an Organisationseinheiten, Personen, Aktivitäten oder Projekten. Sie folgt nicht automatisch aus einer Mitgliedschaft in einer Organisationseinheit oder Initiative.

**Beispiel:** Zwei Abteilungen arbeiten zu „Klimawandel“. Der Forschungsbereich verbindet ihre Personen und Ergebnisse unabhängig von der organisatorischen Zuordnung.

Diese Struktur passt, wenn ihr Forschung thematisch sichtbar machen und über Abteilungsgrenzen hinweg auswerten möchtet. Die flexiblen Zuordnungen müssen dafür aktiv gepflegt werden.

[Anleitung zu Forschungsbereichen](../users/topics.md)

## 2. Organisationseinheiten: institutionelle Hierarchie

Organisationseinheiten (`units`) bilden den Aufbau des Instituts ab, etwa Institut → Abteilung → Arbeitsgruppe. Personen werden Einheiten zugeordnet; Mitgliedschaften können mit Zeiträumen versehen werden. Über die Hierarchie ergeben sich auch Zugehörigkeiten zu übergeordneten Einheiten.

Bei Aktivitäten berücksichtigt OSIRIS die Personenzuordnungen und die dafür geltenden zeitlichen Zuordnungsregeln. So lassen sich Ergebnisse organisatorischen Einheiten zurechnen, ohne für jede Aktivität eine strategische Zuordnung festlegen zu müssen.

**Beispiel:** Eine Person arbeitet in der Arbeitsgruppe „Klimamodellierung“ innerhalb der Abteilung „Erdsysteme“. Beide Einheiten können für organisatorische Auswertungen relevant sein.

Diese Struktur passt für institutionelle Verantwortung, Leitung und organisatorische Berichte. Ein thematischer Querschnitt sollte nicht allein deshalb als Einheit angelegt werden, weil er ebenfalls „Arbeitsgruppe“ heißt.

[Anleitung zu Organisationseinheiten](../users/units/index.md)

## 3. Initiativen: Missionen, Arbeitsgruppen und gemeinsame Ziele

<!-- md:version 3.0.0 -->
<!-- md:feature -->

Initiativen (`initiatives`) sind ab **Version 3.0.0** eine eigene, optionale Struktur. Sie bündeln gemeinsame Vorhaben und deren Ergebnisse. Ein Institut kann sie beispielsweise **Missionen** oder **Arbeitsgruppen** nennen. Entscheidend ist ihre Aufgabe, nicht der Name: Eine Arbeitsgruppe kann eine feste Organisationseinheit oder eine abteilungsübergreifende Initiative sein.

Das Formular einer Initiative wird im Form-Builder konfiguriert. Es kann neben Name und Laufzeit beispielsweise Beschreibung, Mitglieder mit Rollen, Regionen oder Partner enthalten. Personenmitgliedschaften sind optional und unabhängig davon, wer an verknüpften Aktivitäten mitwirkt.

### Optionale Objectives

Eine Initiative kann mehrere Objectives enthalten. Jedes Objective gehört genau zu einer Initiative und hat feste Eingaben für Kennung, Titel, Beschreibung, Typ und Laufzeit. Eigene Personenmitgliedschaften gibt es auf dieser Ebene nicht.

Inhalte werden bewusst einer oder mehreren Initiativen beziehungsweise Objectives zugeordnet. Welches Auswahlfeld angeboten wird und ob eine Auswahl verpflichtend ist, bestimmt die Administration im jeweiligen Formular. Eine Objective-Zuordnung stellt automatisch auch den Bezug zu ihrer Initiative her. Eine Projektzuordnung allein ersetzt diese Auswahl nicht.

### Ideen für den Einsatz

<!-- md:version 3.0.0 -->

Ab **OSIRIS 3.0.0** könnt ihr Initiativen für viele Formen gemeinsamer Arbeit nutzen. Die folgenden Beispiele sind Anregungen; sie lassen sich an eure Einrichtung anpassen.

| Möglicher Anwendungsfall | Beispiel für eine Initiative | Mögliche Objectives |
| --- | --- | --- |
| Strategische Forschungsprogramme | „Gesunde Städte“ | Umweltbelastungen untersuchen, Präventionsansätze entwickeln |
| Institutsübergreifende Zusammenarbeit | Gemeinsamer Forschungsschwerpunkt mehrerer Einrichtungen | Methoden zusammenführen, gemeinsame Datengrundlage schaffen |
| Verteilte Infrastrukturnetzwerke | Zusammenarbeit zu einem wissenschaftlichen Anwendungsgebiet | Ressourcen interoperabel machen, Referenzdaten bereitstellen |
| Zeitlich begrenzte Taskforces | Zusammenarbeit zu einer neuen wissenschaftlichen oder gesellschaftlichen Herausforderung | Wissensstand zusammentragen, Handlungsempfehlungen veröffentlichen |
| Open-Science-Programme | „Offene und reproduzierbare Forschung“ | Forschungsdaten zugänglich machen, reproduzierbare Arbeitsabläufe etablieren |
| Transfer und Politikberatung | Austauschplattform zu Klimaanpassung | Kommunen beraten, Praxispartner einbinden, Empfehlungen entwickeln |
| Nachwuchsnetzwerke | Institutsübergreifendes Postdoc-Netzwerk | Mentoring organisieren, gemeinsame Veranstaltungen durchführen |
| Regionale Partnerschaften | Forschungsnetzwerk für eine Küstenregion | Monitoring abstimmen, lokale Akteure beteiligen |
| Interne Weiterentwicklung | Programm für nachhaltigen Forschungsbetrieb | Ressourcenverbrauch untersuchen, Maßnahmen erproben |
| Wiederkehrende Gemeinschaftsaufgaben | Gemeinsame Expeditionen oder Messkampagnen | Einzelne Kampagnen mit ihren Ergebnissen bündeln |
| Explorative Forschung | „Neue Ideen für die Bioökonomie“ | Ansätze erproben, Kooperationen aufbauen, Folgevorhaben vorbereiten |

Eine Initiative kann mehrere Projekte, Personen und unterschiedliche Ergebnisarten unter einem gemeinsamen Dach verbinden und länger bestehen als einzelne Förderprojekte. Das ist beispielsweise für institutsübergreifende Forschungsverbünde und verteilte Infrastrukturnetzwerke interessant.

Die Beispiele legen kein festes Modell vor: Eine Initiative kann ein strategisches Programm, eine Community, ein gemeinsames Vorhaben oder eine zeitlich begrenzte Zusammenarbeit abbilden. Welche Angaben und Zuordnungen dafür sinnvoll sind, bestimmt eure Einrichtung über die konfigurierbaren Formulare. Auch Initiativen ohne Mitglieder oder ohne Objectives sind möglich. Objectives können konkrete Ziele oder thematisch gegliederte Beiträge beschreiben; sie müssen keine messbaren Jahresziele sein.

OSIRIS dokumentiert dabei Zusammenhänge und Ergebnisse. Aufgabenverteilung, Terminplanung und Fortschrittssteuerung werden durch die Initiative allein nicht abgebildet.

### Laufzeiten und Auswertung

Abgeschlossene und archivierte Initiativen und Objectives bleiben mit ihren Verknüpfungen erhalten. Bei Aktivitäten richtet sich die reguläre Auswahl nach dem Aktivitätsdatum, damit auch vergangene Ergebnisse nachgetragen werden können.

OSIRIS stellt zugehörige Inhalte, Filter, Berichte, Exporte, API-Zugriffe und eine Statistik bereit. Missionsplanung und Plan-Ist-Vergleiche verbleiben in externen Systemen. Eine Auswertung vergangener Zeiträume verwendet die heute gespeicherten Daten und Beziehungen; sie rekonstruiert keinen früheren Datenbankstand.

[Initiativen nutzen](../users/initiatives/index.md) · [Initiativen konfigurieren](../admins/content/initiatives.md)

## Welche Struktur passt?

| Frage | Passende Struktur |
| --- | --- |
| Zu welchen Themen forschen wir, unabhängig von Abteilungen? | Forschungsbereiche |
| Wer gehört organisatorisch wohin, gegebenenfalls mit zeitlicher Historie? | Organisationseinheiten |
| Welche gemeinsamen Vorhaben, Missionen oder strategischen Arbeitsgruppen verfolgen wir? | Initiativen, ab 3.0.0 |
| Welche konkreten Ziele innerhalb eines Vorhabens unterstützen unsere Ergebnisse? | Objectives einer Initiative, ab 3.0.0 |
| Sollen Ergebnisse aus Personenmitgliedschaften organisatorisch zugerechnet werden? | Organisationseinheiten |
| Sollen Forschende bewusst einen Beitrag zu einem Vorhaben oder Ziel auswählen? | Initiativen oder Objectives, ab 3.0.0 |

Ihr müsst euch nicht institutweit für nur eine Struktur entscheiden: Eine Publikation kann einer Organisationseinheit zugerechnet, einem Forschungsbereich zugeordnet und mit einem Objective einer Initiative verknüpft sein. Diese Beziehungen drücken unterschiedliche Dinge aus und ersetzen einander nicht.
