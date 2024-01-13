# Dokumentation für A*-Algorithmus zur Wegfindung
## Einleitung
Dieses Skript implementiert den A*-Algorithmus zur Wegfindung in einem Graphen. Der Algorithmus sucht den kürzesten Weg zwischen zwei Punkten basierend auf einer Heuristik. Die Koordinaten der Punkte und die Distanzen zwischen ihnen werden aus einer CSV-Datei eingelesen, und der gefundene Weg wird in einem gerichteten Graphen visualisiert.

## Struktur des Codes
### 1. Konfiguration
1.1 _get_status(status, progress)
Setzt den Status des Algorithmus und den Fortschritt in einer Statusdatei.
1.2 conf()
Liest eine Konfigurationsdatei ein, um Ordnerpfade für CSV-Dateien, Log-Dateien und Exporte zu konfigurieren.
### 2. A*-Algorithmus
#### 2.1 class AStarGraph
##### 2.1.1 __init__(self, data)
Initialisiert die AStarGraph-Klasse mit den gegebenen Daten.
##### 2.1.2 heuristic(self, start, goal)
Berechnet die heuristische Schätzung zwischen zwei Knoten.
##### 2.1.3 neighbors(self, node)
Gibt die Nachbarn eines Knotens zurück.
##### 2.1.4 a_star_search(self, start, goal)
Führt den A*-Algorithmus aus und gibt den gefundenen Weg zurück.
#### 2.2 create_data_model()
Liest Koordinaten der Punkte aus einer CSV-Datei, berechnet die Distanzmatrix und gibt das Datenmodell zurück.
### 3. Hauptalgorithmus
#### 3.1 main()
Steuert den A*-Algorithmus, visualisiert den gefundenen Weg in einem Graphen und speichert ein Bild der Route.
### 4. Hilfsmethoden
#### 4.1 find_full_path(graph, start_node, end_node)
Verwendet den A*-Algorithmus, um den Pfad zwischen Start- und Endknoten zu finden.
#### 4.2 print_solution(manager, routing, solution)
Gibt die Lösung der Route aus.
## Verwendung
Führen Sie das Skript aus.
Überprüfen Sie den Fortschritt in der Statusdatei "status.fll".
Betrachten Sie das Bild "shortest_path_a_star.png", das den gefundenen Weg visualisiert.
