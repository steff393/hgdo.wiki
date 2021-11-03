# Bedienung per Taster
Zwischen dem Pin D3 und GND kann ein Taster angeschlossen werden. Die Steuerung funktioniert genauso wie die "normalen" Taster.  
Über die Parameter cfgTimeOn und cfgTimeOff kann der Taster zeitgesteuert aktiviert werden.

##### Beispiel
    "cfgTimeOn": 11, "cfgTimeOff": 13  
Der Taster ist nur von 11:00 Uhr bis 13:00 Uhr nutzbar. Außerhalb dieser Zeit wird er ignoriert.

##### Default
    "cfgTimeOn": 24, "cfgTimeOff": 0  
Der Taster ist dauerhaft gesperrt (da Stunde nie > 24 und < 0).

# Automatisches Schließen
Das Tor kann z.B. abends automatisch geschlossen werden. Aus Sicherheitsgründen erfolgt das Schließen zweistufig:
- kurze Bewegung nach unten
- Wartezeit
- vollständiges Schließen

##### Beispiel
    "cfgAcTime": 22, "cfgAcDur1": 2, "cfgAcDur2": 30
Wenn das Tor um 22:00 Uhr nicht geschlossen ist, wird es 2s lang Richtung Tief angesteuert und stoppt dann für 30s. Anschließend wird es vollständig geschlossen.   

##### Default
    "cfgAcTime": 24, "cfgAcDur1": 2, "cfgAcDur2": 30  
Die Funktion ist deaktiviert (da Stunde nie > 24)
  
# Paketdienst-Funktion (Beta)
Die Paketdienst-Funktion ist sinnvoll in Kombination mit dem Tastenfeld. Sie ermöglicht, dass bei speziellen Codes (die z.B. bei DHL, etc. hinterlegt sind) das Tor nicht ganz öffnet, sondern nur auf die Lüftungsposition fährt.  
Der Paketdienst kann dann seine Päckchen in die Garage schieben und das Tor schließt sich nach 15s automatisch wieder.  
**Achtung:** Eine Öffnungsweite von mehr als 30cm darf nur eingestellt werden, wenn eine Lichtschranke vorhanden ist.  

Die Funktion kann zeitabhängig freigegeben werden (s. Bedienung per Taster)  
**Achtung:** Die Funktion ist derzeit noch in Erprobung.

##### Default
    "cfgPdTimeOn": 24, "cfgPdTimeOff": 0  
Die Funktion ist dauerhaft gesperrt (da Stunde nie > 24 und < 0).
  
  
# Bedienung per Tastenfeld
Ein 4x4-Tastenfeld in Kombination mit einem PCF8574 kann per I2C verbunden werden.  

SDA: Pin D5  
SCL: Pin D6  
I2C-Adresse: 0x20 (= alle Jumper am PCF8574 gesteckt)  
  
<img src="https://i.ibb.co/K2q8grm/KeyPanel.png">  
  
Um die Funktion zu aktivieren muss unter http://x.x.x.x/edit eine Datei namens "code.txt" erstellt werden in folgendem Format:  

    0000;0;Name;  
    9999;0;Zwei;  
    1234;1;DHLUPS;  

Der Code muss genau 4 Zeichen lang sein und darf nicht mit "D" beginnen ("D" ist reserviert für das Schließen des Tores).
Die Zahl danach gibt die Funktion an:  
- 0: Öffnen
- 1: Paketdienst-Funktion  

Zuletzt muss ein maximal 10 Zeichen langer Name angeben werden.  

Mit Betätigung der 1. Taste startet ein Timer. Nach 8s kann erneut ein Code eingegeben werden (z.B. nach Vertippen). Die Funktion wird gesperrt wenn zu oft ein falscher Code eingegeben wurde.  

# Bedienung per RFID
Um die Funktion zu aktivieren muss unter http://x.x.x.x/edit eine Datei namens "rfid.txt" erstellt werden in folgendem Format:  

    1234abcd;Name;  
    deadbeef;Zwei;  
    aa55aa55;Drei;  

Der Code des RFID-Tags muss genau 8 Zeichen lang sein. Der Name darf maximal 10 Zeichen lang sein.  
  
# Aufzeichnung der letzten Fahrten
Unter http://x.x.x.x/edit werden die letzten Fahrten aufgezeichnet. Der Dateiname ist Monat.txt, z.B. 11.txt  
Die Dateien werden nach 3 Monaten gelöscht (cfgLogMonths).  

##### Beispiel
    03.11.2021, 13:50:44: Tastenfeld: Code 0000
    03.11.2021, 13:50:45: Tastenfeld: Öffnen
    03.11.2021, 13:50:59: Unbekannt:  Offen
    03.11.2021, 13:54:43: Tastenfeld: Schließen
    03.11.2021, 13:55:04: Unbekannt:  Geschlossen
    03.11.2021, 14:06:20: Taster:     Öffnen