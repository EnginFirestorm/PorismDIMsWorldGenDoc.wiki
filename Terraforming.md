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

Konvertiert eine absolute Block World Koordinate zu einer relative Block Chunk Koordinate (Die Blockposition im dazugehörigen Chunk)

## Block Chunk Pos To Block World Pos

Konvertiert eine relative Block Chunk Koordinate zu einer absolute Block World Koordinate (Die Position des Block in der Welt)

## Block World Pos To Chunk Pos

Konvertiert eine absolute Block World Koordinate zu einer absolute Chunk World Koordinate (Die Chunk Position beim Speichern und Laden)

## Chunk Pos To Block World Pos

Konvertiert eine absolute Chunk World Koordinate zu einer absolute Block World Koordinate (Der Startpunkt des Chunks in Blocks)

## Block Chunk Pos To Block Chunk Index

Konvertiert eine relative Block Chunk Koordinate zu einem Block Chunk Index (Der Index des Blocks im gespeicherten Array des Chunks)

## Block Chunk Index To Block Chunk Pos

Konvertiert einen Block Chunk Index zu eine relative Block Chunk Koordinate (Die Blockposition im dazugehörigen Chunk)

## Material To Material Index

Konvertiert eine Material Referenz zu einem Material Index (Der Index wird zum Speichern und Laden eines Materials verwendet)
Du wirst diese Funktion brauchen um den Index des Materials zu ermitteln mit dem du einen Block überschreiben willst.

## Material Index To Material

Konvertiert einen Material Index zu einer Material Referenz (Das tatsächliche Material von UE5 mit dem du den Mesh renderst)
Diese Funktion ist notwendig um herauszufinden, welches Material welchem Index in den Save Files entspricht.

## Get Chunk World Hit By Hit Result

Konvertiert ein UE5 "Hit Result" zu einen "Chunk World Hit".
Achtung! das wird nach unserem Wissen nur mit einem Trace Hit Funktionieren, da ein Kollision Hit nicht alle angaben über das Mesh enthält, somit ist dann auch keiner Ermittlung des Blocks über diese Funktion möglich.
Die Konvertierung kann auch nur dann gelingen, wenn der Trace auch wirklich den World Generator Mesh getroffen hat, die Funktion wird bei Problemen immer "Check Success" false zurückgeben.

## Get Block Value By Block World Pos

Ruft den angegebene Block World Koordinate in den Speicherdaten auf, das braucht etwas Zeit im Game Thread und sollte entsprechend nicht in zu großem Stil angefragt werden. (Es wird hierfür später noch eine Funktion zum abrufen von Listen erstellt)
Diese Funktion kann nur auf bereits generierte Bereiche Angewandt werden und wird 0 zurückgeben wenn die Fläche noch nicht vorbereitet wurde.
Es wird nur the highest detail level abgefragt, Entsprechend werden wird du auch 0 zurück kriegen, selbst wenn der Bereich einmal optisch angezeigt wurde.
Wenn du eine entfernte Position prüfen musst, versuch am besten immer zuvor einen "Chunk World Walker" an dies Stelle zu setzten um den Bereich Generieren zu lassen.

## Get Block Value By Block World Pos Level

So wie "Get Block Value By Block World Pos" nur das du hier auch von anderen detail level abfragen kannst.

## Set Block Value By Block World Pos

Überschreibt einen Block mit Hilfe der Block World Koordinate im Speicher, Es kann dabei auch angegeben werden ob die Betroffenen Chunks neu geladen werden. Diese Funktion benötigt zum überschreiben etwas Zeit im Game Thread und sollte nicht zu häufig aufgerufen werden.
Die neu Berechnung der Chunks erfolgt natürlich nicht Im Game Thread und ist normalerweise, nach einigen Millisekunden abgeschlossen.