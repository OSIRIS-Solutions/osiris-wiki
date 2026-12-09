---
tags:
  - Troubleshooting
  - MongoDB
  - PHP
  - cURL
---


# Troubleshooting


Für den Fall, dass etwas schief laufen sollte, sammle ich hier ein paar Tipps, die mir selbst oder anderen Nutzern schon weitergeholfen haben.

### Anscheinend kann OSIRIS keine Verbindung zu MongoDB aufbauen. Ich bekomme den Fehler `No suitable servers found`.


Bei mir lag das an der Kommunikation von MongoDB über http. Im Detail scheint die SELinux-Policy MongoDB blockiert zu haben. Folgender Befehl hat das Problem bei mir gelöst:


```bash
setsebool -P httpd_can_network_connect on
```


## PHP-cURL fehlt

Fehlen Ergebnisse externer Abfragen oder erscheint im PHP-Fehlerprotokoll `Call to undefined function curl_init()`, prüfe, ob die PHP-Erweiterung **cURL** installiert und aktiviert ist. OSIRIS verwendet sie für ausgehende HTTP-Anfragen. Ein funktionierendes `curl` im Terminal belegt nur, dass das separate Kommandozeilenprogramm vorhanden ist.

### Kommandozeile prüfen

```bash
php --ri curl
php --ini
```

Der erste Befehl muss `cURL support => enabled` ausgeben. Der zweite zeigt die vom CLI-PHP geladenen Konfigurationsdateien. Verwende bei mehreren PHP-Versionen den PHP-Aufruf, der auch eure CLI-Jobs ausführt.

### Webserver prüfen

Apache beziehungsweise PHP-FPM können eine andere PHP-Version oder `php.ini` als die Kommandozeile verwenden. Für eine Prüfung kannst du vorübergehend eine PHP-Datei im Webverzeichnis derselben Instanz anlegen und im Browser aufrufen:

```php
<?php
header('Content-Type: text/plain; charset=utf-8');
echo extension_loaded('curl') && function_exists('curl_init')
    ? 'PHP-cURL ist verfügbar.'
    : 'PHP-cURL fehlt.';
```

Entferne die Prüfdatei anschließend wieder. Fehlt die Erweiterung, installiere beziehungsweise aktiviere sie für genau diese PHP-Version und starte den zuständigen Dienst neu. Die Installationsanleitungen für [Linux](install/linux.md) und [Windows/XAMPP](install/windows.md) beschreiben die Einrichtung.

Ist cURL verfügbar, aber ein Abruf schlägt weiterhin fehl, prüfe die konkrete Fehlermeldung im PHP-Protokoll. Beispielsweise können auch Proxy-Einstellungen, DNS, Zertifikate oder ausgehende Netzwerkverbindungen die Anfrage verhindern.
