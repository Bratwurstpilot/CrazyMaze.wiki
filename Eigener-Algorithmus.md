# Integriere deinen Algorithmus
## Vorlage einhalten

## Datei GameInfo
Füge den Namen des neuen Bots in den Listen "self.single" und "self.tournament" hinzu.

## Datei LabTest
Füge in der Funktion weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>:`

`player = <Agent Klasse>(start[0] + (1-playernum) * linewidth + (width-2) * linewidth * playernum, start[1] + (1-playernum) * linewidth + (height-2) * linewidth * playernum, 1, linewidth, linewidth, playerNumber=playernum, transport = tpSpots)`


Füge in der Funktion weiterführend folgendes hinzu:
`elif gameInfo == <weiterführende Zahl>: 
      return [<Bildpfade>]`

## Datei Tournament

Füge in der Funktion weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>:`

`player = <Agent Klasse>(start[0] + (1-playernum) * linewidth + (width-2) * linewidth * playernum, start[1] + (1-playernum) * linewidth + (height-2) * linewidth * playernum, 1, linewidth, linewidth, playerNumber=playernum, transport = tpSpots)`


Füge in der Funktion weiterführend folgendes hinzu:

`elif gameInfo == <weiterführende Zahl>: 
      return [<Bildpfade>]`

## Datei Create

Füge in der Funktion weiterführend folgendes hinzu:

`if gameInfo.player[player] == 2:
            object.entities[-(player)].getTextureComponent().setTextureSet(["Source/Game/Files/Echse_1.png", "Source/Game/Files/Echse_2.png"], (450,450), reflectX=bool(player))
            object.entities[-(player)].positionX = 230 * (1-player) + 1240 * player
            object.entities[-(player)].positionY = 260`