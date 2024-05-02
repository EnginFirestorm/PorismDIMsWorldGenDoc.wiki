Nun abhängig davon wie du diese Dokumentation gerade betrachtest, hast du vielleicht schon gelesen, das Terraforming ein größerer Teil vom "World Generator" (ChunkWorld) Actor ist und somit alle hier genannten Funktionen auch über diesen Actor angesteuert werden können.

Per Definition für jeden neu Einsteiger in die Spieleentwicklung, Terraforming beschreibt beschreibt in Spielen meistens das Konzept die Spieleoberfläche mehr oder weniger permanent zu verändern, um so auf die Aktionen des Spielers oder der Simulierten Umwelt selbst zu reagieren.
In unserem Fall ist es so, das du durch die bereitgestellten Funktionen relative frei Daten vom Generator abfragen und umschreiben kannst.

Ein Beispiel wäre, das du etwas von der Oberfläche abbauen möchtest um die Ressourcen zu erhalten, hierfür wären dann folgende Arbeitsschritte ganz sinnvoll:
- Ein "Line Trace" von der Unreal Engine, z.b. pro Frame während die abbautaste gedrückt gehalten wird.
- Dieser kann dann wenn er den "World Generator" getroffen hat von "Get Chunk World Hit By Hit Result" in einen "Chunk World Hit" umgewandelt werden.
- Aus dem "Chunk World Hit" kannst du dann bestimmen welches "Material" getroffen wurde und alle weiteren Aktionen planen, solltest du nun mit Abbau raten arbeiten, wirst du dir die "Block World Pos" und das "Material" notieren müssen und jetzt einen Countdown abwarten.
- Nach erreichen von der gewünschten Zeit ohne das es in einem der Frames eine Unterbrechung gab, kannst du nun mit der Funktion "Set Block Value By Block World Pos" diese Position im "World Generator" verändern und für dein Spiel alle weiteren Aktionen für dieses Material ausführen.

Natürlich gibt es auch noch deutlich mehr Anwendungsfälle als nur diesen aber, die kennst du bereits sicherlich schon besser wie wir.
Mit diesen Worten weiter zum "Chunk World Hit"

# Chunk World Hit

Hierbei handelt es sich um ein Struct das von der Analyse Funktion "Get Chunk World Hit By Hit Result" erzeugt wird.
Dieses ist die Perfekte Grundlage, wenn man Kollision bezogenen Aktionen vorbereiten oder ausführen will.

## Material
Das tatsächliche Unreal Engine Material, das beim Hit getroffen wurde.

## MaterialIndex
Die Position des Materials in der World Generator Material Liste "World Materials", notwendig zum schreiben in die Savedaten.

## Chunk
Der tatsächliche Chunk des World Generators, der beim Hit getroffen wurde.

## Detail Level
Das Detail Level / LOD, das beim Hit getroffen wurde.

## Block Chunk Index
Der Index der getroffenem Blocks im Chunk.

## Block Chunk Pos
Die Position des getroffenem Blocks im Chunk.

## Block World Pos
Die Position des getroffenem Block im World Generator.

## Chunk Was Ready To Use
Eine Info ob der Chunk beim Hit in einem Stabilem zustand war. Wenn diese Variable False ist, bedeutet das das der Chunk bereits vor kurzem bearbeitet wurde und noch nicht geupdatet wurde, somit könnte die Kollision des getroffenem Blocks veraltet sein.

Behalte das bitte im Hinterkopf, wenn du einen Block z.b. nicht doppelt abbauen möchtest, sollte in diesem Fall zu warten oder den Generator explizit nach dem Zustand diese "Block World Pos" fragen. (Ein Chunk Update benötigt im solo player je nach Chunk Größe  3-20 Millisekunden, es ist also in dem fall auch ok ein paar Frames zu warten und es dann nochmal zu versuchen )

## Check Success
Steht diese Variable auf false, war der "Chunk World Hit" erfolglos und du brauchst nicht länger damit zu arbeiten, da die restlichen Daten unbrauchbar sind. Ursache könnte hier für der zustand des World Generators sein z.b. wenn er gestoppt ist, oder ein kritischer lock, da der chunk gerade bearbeitet wird, da hilft im Normalfall dann nur warten.

# Functions

## Block World Pos To Block Chunk Pos

## Block Chunk Pos To Block World Pos

## Block World Pos To Chunk Pos

## Chunk Pos To Block World Pos

## Block Chunk Pos To Block Chunk Index

## Block Chunk Index To Block Chunk Pos

## Material To Material Index

## Material Index To Material

## Get Chunk World Hit By Hit Result

## Get Block Value By Block World Pos

## Set Block Value By Block World Pos