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