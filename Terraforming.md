Nun abhängig davon wie du diese Dokumentation gerade betrachtest, hast du vielleicht schon gelesen, das Terraforming ein größerer Teil vom "World Generator" (ChunkWorld) Actor ist und somit alle hier genannten Funktionen auch über diesen Actor angesteuert werden können.

Per Definition für jeden neu Einsteiger in die Spieleentwicklung, Terraforming beschreibt beschreibt in Spielen meistens das Konzept die Spieleoberfläche mehr oder weniger permanent zu verändern, um so auf die Aktionen des Spielers oder der Simulierten Umwelt selbst zu reagieren.
In unserem Fall ist es so, das du durch die bereitgestellten Funktionen relative frei Daten vom Generator abfragen und umschreiben kannst.

Ein Beispiel wäre, das du etwas von der Oberfläche abbauen möchtest um die Ressourcen zu erhalten, hierfür wären dann folgende Arbeitsschritte ganz sinnvoll:
- Ein "Line Trace" von der Unreal Engine, z.b. pro Frame während die abbautaste gedrückt gehalten wird.
- Dieser kann dann wenn er den "World Generator" getroffen hat von "Get Chunk World Hit By Hit Result" in einen "Chunk World Hit" umgewandelt werden.
- Aus dem "Chunk World Hit" kannst du dann bestimmen welches "Material" getroffen wurde und alle weiteren Aktionen planen, solltest du nun mit Abbau raten arbeiten, wirst du dir die "Block World Pos" und das "Material" notieren müssen und jetzt einen Countdown abwarten.
- Nach erreichen von der gewünschten Zeit ohne das es in einem der Frames eine Unterbrechung gab, kannst du nun mit der Funktion "Set Material By Block World Pos" diese Position im "World Generator" verändern und für dein Spiel alle weiteren Aktionen für dieses Material ausführen.

Natürlich gibt es auch noch deutlich mehr Anwendungsfälle aber, diese kennst du bereits sicherlich schon besser wie wir.
Mit diesen Worten weiter zum "Chunk World Hit"

# Chunk World Hit

## Material

## Chunk

## Detail Level

## Block Chunk Index

## Block Chunk Pos

## Block World Pos

## Chunk Was Ready To Use

## Check Success

# Functions

## Block World Pos To Block Chunk Pos

## Block Chunk Pos To Block World Pos

## Block World Pos To Chunk Pos

## Chunk Pos To Block World Pos

## Block Chunk Pos To Block Chunk Index

## Block Chunk Index To Block Chunk Pos

## Material To Material Index

## Get Chunk World Hit By Hit Result

## Set Material By Block World Pos