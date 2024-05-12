# Statistische Auswertung der Algorithmen

## Methodik zur Auswertung

Zur Auswertung werden zwei Bots im Turnier Modus des Spiels gegeneinander antreten. Die Ergebnisse der Spiele werden in einem .txt file gespeichert (standardmäßig games.txt). Die Anordnung der Daten ist standardmäßig auf Spieler1, Spieler2, Spieler1Münzen, Spieler2Münzen gesetzt. Zum Auslesen der Daten wird das Statstool (Crazymaze/Game/Result/Statstool.py) genutzt, womit auch Grafiken für die Daten generiert werden. Ein Auslesevorgang hängt die Daten an die bestehenden Daten aus vergangenen Durchläufen an. Gespeichert werden die Ergebnisse in der, in Statstool.py, festgelegten Datei.

## Fairness des Spiels

Um die Fairness des Spiels zu gewährleisten, wurden Daten aus 2x1000 Spielen mit jeweils den gleichen Bots erhoben. Eine Definition des Fairnessbegriffs wurde hierbei als ausgeglichene Anzahl an Siegen und relativ gesehen hohen Anteil an Unentschieden(>= 20%) festgelegt.

## Erweiterter A* vs TSP 

Um die Frage zu beantworten, welcher der beiden Bots.