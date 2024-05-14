# Statistische Auswertung der Algorithmen

## Methodik zur Auswertung

Zur Auswertung werden zwei Bots im Turnier Modus des Spiels gegeneinander antreten. Die Ergebnisse der Spiele werden in einem .txt file gespeichert (standardmäßig games.txt). Die Anordnung der Daten ist standardmäßig auf Spieler1, Spieler2, Spieler1Münzen, Spieler2Münzen gesetzt. Zum Auslesen der Daten wird das Statstool (Crazymaze/Game/Result/Statstool.py) genutzt, womit auch Grafiken für die Daten generiert werden. Ein Auslesevorgang hängt die Daten an die bestehenden Daten aus vergangenen Durchläufen an. Gespeichert werden die Ergebnisse in der, in Statstool.py, festgelegten Datei.

## Fairness des Spiels

Um die Fairness des Spiels zu gewährleisten, wurden Daten aus 2x1000 Spielen mit jeweils den gleichen Bots erhoben. Eine Definition des Fairnessbegriffs wurde hierbei als ausgeglichene Anzahl an Siegen und relativ gesehen hohen Anteil an Unentschieden(>= 20%) festgelegt.

## Erweiterter A* vs TSP 

Um die Frage zu beantworten, welcher der beiden Bots besser im Spiel abschneidet, wurde ein Turnier für die jeweiligen Agenten ausgeführt. Um deutliche Werte zu erlangen, wurde das Turnier mit je 1000 Spielen in einer Startaufstellung und gespiegelter Aufstellung durchgeführt. Die erhobenen Statistiken weisen einen statistisch signifikanten Unterschied in den Gewinnzahlen der beiden Bots auf, wobei der erweiterte A* Agent die meisten Spiele für sich entscheiden konnte. Die Statistische Signifikanz lässt sich durch die lokale Optimalität sowie das Up-to-Date-Prinzip des A* erklären, was bei Anwendung des TSP Algorithmus wiederum zum Ändern des globalen Optimums führt und so keine annähernd gute Lösung garantiert werden kann.
![](https://i.imgur.com/kYQBXFf.png)