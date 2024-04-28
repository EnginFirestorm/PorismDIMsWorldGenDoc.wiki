Das "ChunkWorldWalker" Interface ist eine Erweiterung für deine wichtigen Spieler relevanten Actoren. Es gibt dir die Möglichkeit einen Actor im World Generator (ChunkWorld) zu registrieren, damit der Generator ihn beginnt zu tracken.
Der Effekt vom Tracken ist nun, dass der Generator in regelmäßigen Abständen fehlende Chunks um den Actor herum Generiert und am Leben erhält.

Typische Anwendungsfälle für das Interface sind entsprechend alle Actoren, die auf eine Permanente Simulation Ihres Umfeldes angewiesen sind und nicht degeneriert werden dürfen z.b. Spieler und vielleicht auch Gebäude, Boss Gegner oder Fahrzeuge.
Es könnte nämlich bei einem Übergroßem Actor notwendig sein, diesen separat zu betrachten um sicherzustellen, das die Kollisionen geladen bleichen auch wenn der Spieler ein wenig weiter weck ist.

Um nun auf die Funktionen des Interface einzugehen:

# Get View Distance Multiplier

Eine praktische Möglichkeit die Sichtreichweite dynamisch zu beeinflussen.
Quelle für dies Funktion könnte z.b. eine Einstellung in den Optionen sein oder eine Durchschnittsrechnung basierten auf den FPS.

Beachte im Fall der Durchschnittsrechnung nur, das die Angabe sich nicht zu schnell ädern sollte, da unload und reload von chunks ebenfalls Leistung braucht.

Ebenfalls musst du auch nicht zu viel von der Sichtreichweite abziehen, da wir ja hier mit Volumen arbeiten 50 % weniger Sicht weite sind entsprechend auch 87.5% wenige Belastung für den Computer.

Vorsicht nur, da die Kollisionsweite ebenfalls reduziert wird.

![GetViewDistanceMultiplier](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/74c10a95-7005-4cd5-8f31-06d1b5e84987)

# Get Tracing Vector

Wird für die Sicht Richtung der Actors benötigt, Chunks im Sichtfeld können dann mit einer höheren Priorität bearbeitet werden.

![GetTracingVector](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/5548b48e-30a6-451b-b504-e13982865e9f)

# Get Tracing Location

Dient zur Angabe der UE World Position des Actors, der World Generator wird diese dann zur Bestimmung der benötigten Chunks verwenden.

![GetTracingLocation](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/assets/76613990/d52eac44-ebef-4bc2-abf9-8ba377ae79a2)
