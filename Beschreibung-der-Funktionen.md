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

# Paketdienst-Funktion
Die Paketdienst-Funktion ist sinnvoll in Kombination mit dem Tastenfeld. Sie ermöglicht, dass bei speziellen Codes (die z.B. bei DHL, etc. hinterlegt sind) das Tor nicht ganz öffnet, sondern nur auf die Lüftungsposition fährt.  
Der Paketdienst kann dann seine Päckchen in die Garage schieben und das Tor schließt sich nach 15s automatisch wieder.  
**Achtung:** Eine Öffnungsweite von mehr als 30cm darf nur eingestellt werden, wenn eine Lichtschranke vorhanden ist.  

Die Funktion kann zeitabhängig freigegeben werden (s. Bedienung per Taster)  

##### Default
    "cfgPdTimeOn": 24, "cfgPdTimeOff": 0  
Die Funktion ist dauerhaft gesperrt (da Stunde nie > 24 und < 0).