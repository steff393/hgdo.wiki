## WLAN - Einrichtung / Access Point Mode
Wenn das System keine Verbindung zu einem WLAN herstellen kann, dann öffnet es einen eigenen Access Point mit folgenden Einstellungen:
- SSID: hgdo
- Passwort: hgdo1234

Eingabe der eigenen WLAN-Daten:
- Verbindung mit o.g. WLAN herstellen
- Die Seite http://192.168.4.1 aufrufen (empfohlen: Chrome, Edge)
- Eigenes WLAN auswählen und Passwort eintragen

Das System wird sich mit dem WLAN verbinden und bekommt vom Router eine IP zugewiesen. Falls es nicht beim ersten Mal erreichbar ist, dann bitte einen Reset durchführen um den Webserver zu initialisieren.

Der Access Point ist manchmal instabil, speziell mit Android. Aber mit Laptop/iPhone funktioniert es gut.

Nach Einrichtung wird empfohlen, den Parameter cfgApPass zu verändern und ein individuelles Passwort (mind. 8 Zeichen) auszuwählen. Andernfalls wäre das System bei WLAN-Ausfall leicht angreifbar.

Die WLAN-Daten können mittels http://x.x.x.x/resetwifi auf Default gesetzt werden.

## Software Update
Die *.bin-Dateien können mittels https://github.com/marcelstoer/nodemcu-pyflasher über USB oder per OTA geflasht werden.  
Die html/css/js-Dateien für das Web-Interface können auch nachträglich aus dem 'data'-Verzeichnis hochgeladen werden (über http://x.x.x.x/edit)  
  
Löschen (Erase) ist normalerweise nicht nötig.  
Wenn der ESP8266 vor dem Flashen gelöscht wird, dann werden die WLAN-Zugangsdaten gelöscht und die Konfiguration auf Default-Werte zurückgesetzt!

#### OTA
Vor einem Over-The-Air-Update muss die Kommunikation mit dem Antrieb gestoppt werden: http://x.x.x.x/stopcom  
Erst danach kann über http://x.x.x.x/update die neue *.bin-Datei hochgeladen werden.