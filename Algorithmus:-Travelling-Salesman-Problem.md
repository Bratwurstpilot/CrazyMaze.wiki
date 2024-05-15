# Algorithmus: Travelling Salesman Problem

![](https://i.imgur.com/9FP70IW.png)

## Grundprinzip 

Der TSP-Solver Bot spannt das Labyrinth als Graphproblem des Travelling Salesman Problem (TSP) auf. Aufgrund der NP-Vollständigkeit des TSP ist eine naiv generierte Lösung ein nicht performanter Ansatz, der in seiner Komplexität exponentiell ansteigt. Um eine Lösung performant zu erzeugen, wird hierbei ein evolutionärer Algorithmus benutzt. Dieser ist in der Spielversion mit den Standardeinstellungen von 300 Iterationen und einer Populationsgröße von 300 sowie Turnierselektion und uniform ordnungsbasiertem Crossover ausgestattet. Als Metrik für den Abstand zwischen POI‘s können die A* und Manhattan Distanz verwendet werden. Nach Ablauf der Epochen steht der Pfad fest und wird während des Spiels abgearbeitet.

## Erweitertes Verhalten

Der TSP-Solver Bot reagiert auf grundlegendes Verhalten des Gegners wie das Einsammeln von Münzen und ändert seinen Pfad entsprechend, indem Münzen übersprungen werden. Weiterhin erfolgt eine Evaluierung der Position des Gegners zum eigens verfolgten POI und seinem Ziel. Der Bot agiert nach einem 7 Punkte System, wobei er versucht auf 7 Punkte, einschließlich der Bonuspunkte für das Einkehren ins Ziel, zu kommen. Der Bot evaluiert die Punkte des Gegners und die voraussichtliche Einkehr des Ziels und kann sich frühzeitig entscheiden sein eigenes Ziel ins Auge zu fassen, oder weiter Münzen zu verfolgen.

## Probleme

Das größte Problem des TSP Solver Bots ist die einmalige Auswertung eines guten Pfades zum Start des Spiels, worauf im Verlauf kein Update erfolgt. Somit ist die Güte des Pfades zu einem späteren Zeitpunkt nicht mehr gewährleistet.

## Verbesserungen

Eine mögliche Verbesserung wäre das lokal neue Auswerten einer guten Route, was sich aber stark auf die Performance des Programms auswirken würde.