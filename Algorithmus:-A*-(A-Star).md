# Algorithmus: Erweiterter A*

![Echse](https://freeimage.host/i/J6hrM8b)

## Grundprinzip

Der verbesserte A* Algorithmus ist einer der beiden Basis Algorithmen in Crazymaze. Wie bei allen Algorithmen soll hierbei eine Agenten Basisklasse benutzt werden. Nach dem Setup durchläuft der A* eine Metrik-basierte Suche durch alle Points of Interest im Labyrinth (Münzen und Zielpunkt). Der metrisch beste POI wird hierbei über einen Greedy-Ansatz als nächstes Ziel angenommen. Nach Auswahl des Zielpunkts wird der A* Algorithmus von der derzeitigen bis zur Zielposition ausgeführt und der Pfad durchlaufen.

## Erweitertes Verhalten

Der verbesserte A* Bot hat sehr simples Verhalten im Spiel. Durch die Agenten Basisklasse erhält der Bot Informationen über die Position des Gegners. Durch die Beobachtung seines Sichtbereichs, kann der Bot erkennen, wenn der Gegner eine Münze einsammelt. Wenn dies geschieht, verwirft der Bot die Münze aus seinen POI's und bricht den derzeitigen Pfad ab, wenn die Münze der Endpunkt war.

## Probleme

Trotz der natürlich guten Performance des A* Algorithmus in Labyrinth Spielen, gibt es Ausbaufähige Aspekte des Agenten. Durch die metrisch festgelegte Point of Interest Reihenfolge ist ein vorhersehbares Spielverhalten vorhanden. Die Entscheidungsfindung des Agenten beruht auf simplem Reagieren auf gegnerisches Verhalten und weist keine "intelligente" Zukunftsorientierte Estimation auf.

## Verbesserungen

Verbessrungen für den A* sind beispielsweise die reine Benutzung des A*, sprich der Austausch der metrischen Auswahl nächster Punkte durch einen A* Ansatz mit mehreren Zielen. Weiterhin ist es möglich, die Metrik bei der Auswahl direkt als A* zu wählen, was aber mit der Performance des Spiels abgewägt werden muss. Verbesserungen am dynamischen Spielverhalten des Bots sind auch möglich, beispielsweise die konkrete Anpassung an die derzeitigen Spielregeln. 

