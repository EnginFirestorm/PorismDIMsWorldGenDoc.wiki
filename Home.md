Welcome to the PorismDIMsWorldGenDoc wiki!

In dieser Dokumentation geht es darum, dir die Funktionen und Features von diesem World Generator etwas näher zu bringen, so das du dir einen besseren Eindruck zu dem Produkt machen kannst um selbst in Zukunft wundervolle Welten erschaffen zu können.

Vorab nun, um einige grundlegende Themen abzuklären: 

## Beta Warnung
Dieses Produkt ist im Moment noch im Beta Zustand, aus diesem Grund solltest du beim Kauf und der Verwendung volgende Punkte berücksichtigen:

### Bugs die zum Absturz des Editors oder Datenverlust führen können
Es ist zwar nicht auszuschließen, das dir das auch im späteren Release passiert allerdings muss man klar sagen, das durch die ständige Weiterentwicklung ein erhöhtest Risiko besteht. Sollte dir etwas auf fallen bitte gerne direkt im Discord melden.

### Fehlende Features
Im normal Fall ist es so, das nur Features und Funktionen in diese Doku eingetragen werden die auch existieren.
Allerdings kann es auch vereinzelt passieren, das einige Beschreibungen etwas mehr vielfallt andeuten wie gerade im eigentlichen Produkt vorliegt.
Hier sind dann normalerweise noch Erweiterung geplant.

### Produkt Preis
Es sind während dem Weg zum Release mehrere Preisanpassungen, so das der Kaufpreis langsam steigen wird, gleichermaßen natürlich dann auch die Anzahl der Features.

### Änderung bei Funktionen
Bitte beachten, das jedes Update des Plugins für dein Projekt Vorteile so wie auch Risiken birgt, so kann es sein das du einen Teil von deinem Projekt nach jedem Update reparieren must oder das Generator Ergebnis sich ein wenig ändert.

## World Generator wie ist das zu verstehen?
Bei diesem Produkt handelt es sich um einen recht vielfältigen 3D Voxel Simulator für die Unreal Engine.
Zweck des Plugins ist es deinem Spiel die Möglichkeit zu geben, auf Zufalls Basis eine Weld zu generieren, welche sich dann auch während der Runtime bearbeiten lässt.

## Für wen ist der Generator gedacht?
Ob Anfänger oder fortgeschrittener C++ Entwickler, ist bei der Verwendung nicht wirklich relevant, alle für die Konfigurationen relevanten Variablen und Funktionen sind im Blueprintsystem von Unreal eingebettet, kommentiert und dokumentiert.
Mit Hilfe der bereits vorhanden Beispiel Assets, ist es auch für einen Anfänge bereits in wenigen Stunden möglich seine eigene erste Weld zu generieren.
Da die Source beim Kauf des Plugins mit enthalten ist, bieten sich auch für fortgeschrittener C++ Entwickler viele Möglichkeiten, so das es nicht langweilig wird.

## Gibt es etwas zu beachten?
Das Plugin ist auf Performance ausgelegt, um wirklich das maximum aus den bereitgestellten Ressourcen herauszuholen, das ist auf der einen Seite gut für den Spieler, kann aber manchmal uns als Entwickler vielleicht ein wenig ärgern.
So must du beachten, das nicht alle Features von der Unreal Engine Supportet werden, die du vielleicht gerade von der Komponente erwartet hättest.
Sollte sich dieser Fall für dich ergeben können wir aber gerne eine mögliche Implementation dafür prüfen.

## Was sind den die Features?
Um hier nicht zu sehr ins Detail einzugehen nur einige kurze Sätze:

### FastNoise2
Hierbei handelt es sich wohl um eines der schnellsten Noise Frameworks die für CPUs jemals entwickelt wurden.
Durch die Verwendung des CPUs stehen dem Framework nämlich die SIMD Befehle zur Verfügung, welche hier ausgezeichnet intrigiert wurden und somit eine unglaublich gute Arbeitsleistung ermöglicht.
Bei Interesse bitte auch jedenfalls das repository prüfen und einen stern da lassen: https://github.com/Auburn/FastNoise2 
bearbeitete fork: https://github.com/EnginFirestorm/FastNoise2

### Biome Konfigurationen
Du hast die Möglichkeiten eine Data Table zu erstellen und dem Generator einzustellen, in dieser kannst du eine beliebige Anzahl von Biomes definieren und über bestimmte noise Einstellungen positionieren. Das gibt dir die Möglichkeit die Biome nach einem Zufallsprinzip zu mischen oder absichtlich ein bestimmten stellen zu platzieren.

### Chunk Konfigurationen
Es ist dir freigestellt, wie deine Chunks auszusehen zu haben, welche Form sie haben und welche Features diese Supporten, so kannst du Anhand von einem Dynamischem LOD Konzept definieren, wie die Chunks Gerendert werden dürfen, ob sie Kollisionen haben und ob Schatten angezeigt werden.
Durch das angesprochen LOD Konzept lassen sich auch deutlich höhere Sichtweiten Simulieren ohne einen nennenswerten negative Effekt auf das Spielerlebnis zu haben.
Lass dich nicht von den Bilder aber einschüchtern, der Generator kann auch ohne Probleme kleiner Oberflächen mit z. b. nur einem Chunk anzeigen, es wird auch Android supportet. Es muss also kein Computer sein, es kommt ganz auf deine Vorstellungen an.

### Block Renderstyle
Es wird in der Release Version eine Vielzahl von Render Konzepten geben, die bestimmen wie ein Block in deiner Weld angezeigt werden kann.
So sind bereits jetzt Funktionen zum Rendern von Würfeln implementiert, die es dir ermöglichen Polygone zu verzerren und weich zu zeichnen.

### Terraforming
Das gesamte System ist so aufgesetzt, das die Welt bearbeitet werden kann. Es gibt daher für die einzelnen Anwendungsfälle eine breite Parkette an Funktionen um z. b. eine Block zu ersetzen, an einer Position abzufragen oder den Chunk und das LOD zu bestimmen.

### Multi Threading
Eigentlich selbstverständlich, aber dennoch erwähnenswert. Es ist momentan so, das Implementationen mit 20 Threads ohne Probleme Supportet sein sollten, es können natürlich auch mehr Eingebungen werden, allerdings fehlt und die Hardware um das näher prüfen zu können.
Fast der gesamte Workload findet in einem gesondertem Threadpole statt, es wird soweit möglich immer versucht den Game und Render thread zu entlasten.

### Actor Tracing
Ebenfalls selbstverständlich, eine Funktion um mehrere Actoren beim Generator zu registrieren, so das dieser die Welt um diese herum Generieren kann um am leben hält.

### Cache Funktionen
Der Generator besitzt ein System um bereits generierte Chunks im Memory und auf der Festplatte zu speichern. Diese können dann bei Bedarf erneut abgerufen werden, um die Performance noch weiter zu steigern, so ist es dem Generator möglich die Chunks bis zu 50 mal schneller anzuzeigen.
Speicherplatz ist auf Grund einer schnellen Komprimierung ebenfalls kein Problem.

### Save Funktionen
Funktioniert nach dem gleichen Prinzip wie der Cache, nur das sich diese Daten expliziert auf das Terraforming beziehen.
Ein Großer Vorteil ist, das diese Daten vom Cache getrennt gespeichert werden, dadurch kann man ohne großen Aufwand Welten zwischen Computern verschieben und den Cache einfach neu generieren.
Ebenfalls praktisch ist auch, das bereits der Unreal Editor Terraforming speichert, so könnte man mit den richtigen Tool auch bereits eine Weld in Kombination mit einem Seed vor designen und in den Spieldaten ablegen.

### Pre Generator
Es gibt eine Funktion um Chunks vorauszuladen, die aktuell nicht in Sichtreichweite sind. Auf diese weise kann der Cache dann bereits im Vorfeld vorbereitet werden um die Ladezeiten zu verkürzen.

## Und die Zukunft?

### Multiplayer Support
Ist auf jeden Fall geplant, fehlt aber im Moment noch.

### Material Mixer
Eine Funktion um Material Shader zu überlagern (notwendig für hoch realistische Oberflächen), ist ebenfalls geplant, fehlt aber noch.

### Transparents Support
Wir haben bereits ein Konzept für das Rendern von Transparenten Blöcken, allerdings nicht Implementiert.

### Objekt Platzierungen
Ob Meshes oder in die Welt eingebettete Strukturen in beiden Fällen sinnvolle Feature für den Generator, die dieser Effizient mit erledigen könnte.
Auch für die Implementierung geplant.