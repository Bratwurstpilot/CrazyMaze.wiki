# Integriere deinen Algorithmus
## Vorlage einhalten
In der Datei CustomAgent.py ist eine Vorlage mit wichtigen Attributen und Funktionen.
Diese kann bearbeitet oder kopiert werden.

**def setup()**
Aufsetzen des eigenen Bildbereichs.

**def update()**
Updaten des Bots

**def signal()**
Gibt dem anderen Bot zu einer Münze die eingesammelt wurde.

**def updateStateGame()**
Man kriegt den aktuellen Spielstand

## Datei GameInfo
Füge den Namen des neuen Bots in den Listen "self.single" und "self.tournament" hinzu.

## Datei LabTest
Füge in der Funktion **def setPlayer** weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>:`

`player = <Agent Klasse>(start[0] + (1-playernum) * linewidth + (width-2) * linewidth * playernum, start[1] + (1-playernum) * linewidth + (height-2) * linewidth * playernum, 1, linewidth, linewidth, playerNumber=playernum, transport = tpSpots)`


Füge in der Funktion **def setPlayerTexture** weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>: 
      return [<Bildpfade>]`

## Datei Tournament

Füge in der Funktion def setPlayer weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>:`

`player = <Agent Klasse>(start[0] + (1-playernum) * linewidth + (width-2) * linewidth * playernum, start[1] + (1-playernum) * linewidth + (height-2) * linewidth * playernum, 1, linewidth, linewidth, playerNumber=playernum, transport = tpSpots)`


Füge in der Funktion def setPlayerTexture weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>: 
      return [<Bildpfade>]`

## Datei Create

Füge in der Funktion weiterführend folgendes hinzu:

`if gameInfo.player[player] == <weiterführende nummer>:
            object.entities[-(player)].getTextureComponent().setTextureSet([<Bilderpfade>], (450,450), reflectX=bool(player))
            object.entities[-(player)].positionX = 230 * (1-player) + 1240 * player #Bild mittig ausrichten
            object.entities[-(player)].positionY = 260` #Bild mittig ausrichten