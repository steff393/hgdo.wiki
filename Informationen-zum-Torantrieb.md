## Kompatible Antriebe
Es sollten alle Antriebe funktionieren, die mit der UAP1 Adapterplatine kompatibel sind.  
  
Getestet:
- Supramatic E3 (Index >C)
- Supramatic P3 (Index >C)

## Anzeigen am Display
#### Anzeige "4"
Die Anzeige bedeutet unter anderem "Stop von UAP1 empfangen". Das Stop-Kommando wird z.B. von der Auto-Close-Funktion genutzt.

#### Anzeige "7"
Die Anzeige bedeutet "Kommunikationsfehler mit UAP1". Diese Anzeige kommt immer mal wieder, hat aber nach meinen Beobachtungen keine Auswirkung und wird bei der nächsten Fahrt wieder zurückgesetzt.

## Einstellen der Lüftungsposition
- Position über Taster oder Fernbedienung anfahren
- "PRG" lang drücken
- Menü "43" über Pfeiltasten auswählen
- "PRG" drücken, bis der Punkt "43." erscheint -> Position gespeichert
- Menü verlassen über "00" und "PRG"


## Rücksetzen des Torantriebs
Sobald die UAP1 bzw. hgdo einmalig auf die Anfrage des Torantriebes geantwortet hat, erwartet dieser dauerhaft eine Kommunikation. Nach Entfernen von UAP1 oder hgdo muss daher der Torantrieb auf Werkseinstellungen zurückgesetzt werden, andernfalls ist keine manuelle Bedienung mehr möglich. 
- Antrieb ausstecken
- 10s warten
- "PRG" drücken und **halten**
- Stecker einstecken --> Anzeige "C"
- "PRG" loslassen --> Anzeige "U"
- Tortyp mit Taste "Hoch" einstellen, z.B. "1" für Sektionaltor
- "PRG" drücken --> Anzeige "L"
- "Hoch" drücken --> Lernfahrten starten (7x auf/zu) --> danach Anzeige "11" (blinkend)
- 25s Warten (oder "Hoch" bis "00", dann "PRG")