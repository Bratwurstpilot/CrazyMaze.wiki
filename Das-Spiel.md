# Wie funktioniert das Spiel

## Grundprinzip
"Crazy Maze" ist ein Labyrinthspiel, das in Python mit dem Pygame-Framework entwickelt wurde. Das Ziel des Spiels ist es, das Labyrinth zu durchqueren, Münzen zu sammeln und den Startpunkt des Gegners zu erreichen. Spieler können auch optional Teleporter nutzen, um sich im Labyrinth zu bewegen.
![](https://i.imgur.com/yd4ZA38.png)

## Spielregeln
### Ziel: 
Das Ziel jedes Spielers ist es, das Labyrinth zu durchqueren und den Startpunkt des Gegners zu erreichen, während man Münzen sammelt und den Ausgang findet.
### Münzen: 
Im Labyrinth sind Münzen verteilt, die die Spieler sammeln können. Der erste Spieler, der eine Münze erreicht, erhält Bonusmünzen.
### Teleporter: 
Spieler haben die Möglichkeit, Teleporter im Labyrinth zu nutzen, um sich schneller fortzubewegen. Die Nutzung der Teleporter ist optional und erfordert strategisches Denken. (Spieler links: Leertaste, Spieler rechts: Taste T)
### Bots: 
Neben menschlichen Spielern kann man auch gegen Bots antreten. Man kann auch Bots gegen Bots spielen lassen.

## Tournament

Beim Tournament Modus kann man 2 verschiedene Bots mehrere Runden gegeneinander spielen lassen.
Die Runden kann man in 10er, 50er und 100er Schritten erweitern. Dieser wurde genutzt um die Bots statistisch auszuwerten.

## Funktionsweise
### Python und Pygame: 
Das Spiel wurde mithilfe der Programmiersprache Python und des Pygame-Frameworks entwickelt, was eine einfache Entwicklung und eine ansprechende Grafik ermöglicht.
### Labyrinthgenerierung: 
Das Labyrinth wird zufällig generiert, um jedes Spiel einzigartig zu machen. Dies geschieht mithilfe von Algorithmen zur Labyrinthgenerierung wie dem "Randomized Prim's Algorithm".
### Spielersteuerung: 
Spieler können ihre Spielfiguren mithilfe von Tastatureingaben steuern, um sich im Labyrinth zu bewegen und Münzen zu sammeln. Die Nutzung von Teleportern erfolgt ebenfalls über Tastatureingaben.
### Kollisionserkennung: 
Das Spiel überwacht ständig die Position der Spieler und überprüft auf Kollisionen mit Münzen, Teleportern und dem Startpunkt des Gegners.
### Punkte und Gewinner: 
Spieler erhalten Punkte für das Sammeln von Münzen, das Erreichen des Ausgangs und das Erreichen des Startpunkts des Gegners. Der Spieler mit den meisten Punkten gewinnt das Spiel.

