### Was mein Ihr mit "Detail Level"

Beim "Detail Level" handelt es sich um einen Fantasieausdruck für eine der Definierten Render ebenen im Generator (Etwas ähnliches wie LODs).
Ein gutes Beispiel zur Visualiesierung ist der [Debug](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#debug) Bereich in [World Chunks Data Table](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table).

Als "Detail Level" mit der niedrigsten Qualität wir dann Immer der Bereich Betitelt, welcher am weitesten vom Spieler entfernt ist und in der Tabelle an erster Position steht, sprich das "Detail Level 0".

"Detail Level 0" ist für viele Generator Prozesse von ganz besonderer Bedeutung, da es eine Fundamentale Maßeinheit aus Perspektive des Generators darstellt, Hintergrund dafür ist schließt weck, das Verhalten beim Visualisieren der Chunks.

Um einen Chunk mit einem höheren "Detail Level" Laden zu können, muss zuvor immer der Elten Chunk vom vorherigen "Detail Level" geladen sein.

Als "Detail Level" mit der höchsten Qualitätsstufe wiederum ist dann das Level gemeint, welches den Actor umgibt, sprich der letzte Eintrag in der Liste. Bei diesem "Detail Level n" handelt es ist dann um die richtige Spieloberfläche, du solltest immer versuchen den Generator so zu Hand haben, das die Actoren keine Chance kriegen diesen Bereich zu verlassen.

### Wie ist das jetzt mit den Materialien auf was muss ich achten?

Kommt ganz darauf an in welche Richtung Spiel du gehen möchtest, wenn es etwas realistischer sein sollte wäre ein "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" und dazu dann jeweils "[Material Index](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#material-index)" deine Wahl.

Falls es etwas Klassischer sein soll wirst du das "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" auf jeden Fall leer lassen müssen und dafür mit "[World Materials](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition#world-materials)" und "[Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Biomes-Data-Table#material)" arbeiten dürfen.

Im Fall von Variante A arbeitest du pro "Detail Level" immer nur mit einem Material, dieses sollte dann den Übergang zwischen den Blöcken supporten. Wie das finale Ergebnis dann aussieht ist ganz dir überlassen.

Bei Variante B verfolgen wir einen etwas anderen Ansatz, hier wird dann pro Block Art ein anderes Material zugewiesen, Vorteil dabei ganz klar die performance, da es hierbei nun weniger Instruktionen im Material gibt, Nachteil offensichtlich die Scharfen kanten zwischen den Polygonen.

Wichtig ist auf jeden fall für beide Varianten, das du in den Materialien nur mit der LocalPosition und WorldPosition arbeitetest, wenn es um Texturen geht.
TexturPosition enthält für dich nur bedingt sinnvollen Daten und sollte daher nur im "[Multi Material](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Chunks-Data-Table#multi-material)" verwendet werden.