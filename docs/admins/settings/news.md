---
tags:
    - Neuigkeiten
    - Redaktion
    - Einstellungen
---

# Neuigkeiten konfigurieren

<!-- md:version 3.0.0 -->

Der redaktionelle Workflow ergänzt die Neuigkeiten um eigene Fassungen für Veröffentlichungskanäle wie Webseite oder Newsletter. Die [Anleitung für Autor:innen und Redaktion](../../users/news.md) beschreibt den täglichen Ablauf.

## Workflow aktivieren

Öffne im Admin-Bereich **Funktionen**. Aktiviere **Neuigkeiten** und **Redaktioneller News-Workflow** und speichere die Einstellungen. Ohne den zweiten Schalter bleibt die bisherige Nutzung der Neuigkeiten erhalten. **Sprache der Neuigkeiten** steuert die ein- oder zweisprachige Eingabe des Originals.

## Kanäle einrichten

1. Öffne im Admin-Bereich **Kanäle** und klicke auf **Kanal hinzufügen**.
2. Trage **Name (Englisch)** ein. **Deutscher Name (optional)** und Beschreibungen in beiden Sprachen ergänzen die Auswahl für Autor:innen.
3. Wähle unter **Redaktionelle Textfelder**, ob **Titel**, **Teaser** und **Beitrag** im Kanal-Editor angeboten werden. Ausgeblendete Texte bleiben gespeichert.
4. Setze **Aktiv – verfügbar für neue Anfragen** und entscheide, ob **Veröffentlichte Beiträge im Portfolio anzeigen** gelten soll.
5. Ordne die Kanäle mit den Pfeilen und klicke auf **Speichern**.

Gespeicherte Kanäle kannst du deaktivieren; vorhandene Beiträge bleiben erhalten. Die Portfolio-Ausgabe des Originals steuerst du separat unter **Originalbeitrag** mit **Füge Originalbeiträge in die Portfolio-Ausgabe ein**.

!!! warning "Portfolio-Ausgabe prüfen"
    Kanal-Fassungen werden erst nach redaktioneller Freigabe ausgegeben. **Nur für den internen Gebrauch** verhindert jede Portfolio-Ausgabe. Ältere Originalbeiträge behalten ihre bisherige Freigabe, solange ihre Veröffentlichungsauswahl nicht ausdrücklich geändert wird.

## Rechte vergeben

Verteile die benötigten Rechte unter [Rollen und Rechte](../user_roles/roles_rights.md):

| Recht | Zweck |
| --- | --- |
| `news.add` | News anlegen und Kanäle beantragen. |
| `news.edit-own` | Eigene Originale und noch offene Kanal-Anfragen bearbeiten. |
| `news.editorial` | Redaktionell arbeiten, freigeben und Kanal-Anfragen in der Inbox erhalten. |
| `news.export` | Berichte als HTML oder Word exportieren. |
| `news.outlets` | Kanäle und deren Portfolio-Ausgabe verwalten; alternativ berechtigt `admin.see` dazu. |
| `news.edit` | Originalbeiträge auch anderer Personen anlegen und bearbeiten. |
| `news.see-future` | In der Zukunft geplante News sehen. |
| `news.delete` | Neuigkeiten löschen. |

Das Redaktionsrecht allein erlaubt keine Bearbeitung fremder Originaltexte. Kanal-Einstellungen und Berichtsexport haben jeweils eigene Rechte. Die optionale Autorenprüfung beantwortet die Person, die die Nachricht angelegt hat.

Die Auswahl **Typ** im Originalformular stammt aus dem Vokabular `news-category`; ihre Pflege ist unter [Vokabular bearbeiten](../custom_data/vocabulary.md) beschrieben.
