# Dokumentation für Dijkstra's Algorithmus und Visualisierung
## Einleitung
Dieses Skript implementiert den Dijkstra-Algorithmus zur Berechnung der kürzesten Wege in einem gewichteten Graphen. Es verwendet die Python-Bibliotheken networkx und matplotlib zur Visualisierung der gefundenen Wege. Die CSV-Datei "Dijkstra_data.csv" enthält die Gewichte der Kanten zwischen den Knoten des Graphen.

## Struktur des Codes
### 1. Konfiguration
#### 1.1 Ordner erstellen
Erstellt Ordner für exportierte Bilder, CSV-Dateien und Log-Dateien, falls sie nicht vorhanden sind.
#### 1.2 Statusverwaltung
Die Methode _get_status(status, progress) wird verwendet, um den Fortschritt des Algorithmus zu verfolgen und in einer Statusdatei zu speichern.
### 2. Graph-Klasse
#### 2.1 class Graph
##### 2.1.1 __init__(self, num_of_vertices)
Initialisiert die Graph-Klasse mit der Anzahl der Knoten.
##### 2.1.2 add_edge(self, u, v, weight)
Fügt eine Kante mit Gewicht zwischen den Knoten u und v hinzu.
##### 2.1.3 dijkstra(self, start_vertex)
Führt den Dijkstra-Algorithmus aus und gibt die kürzesten Wege zurück.
### 3. Hauptalgorithmus
#### 3.1 Daten einlesen
Liest die Graphendaten aus der CSV-Datei "Dijkstra_data.csv".
#### 3.2 Graphen erstellen
Erstellt eine Liste von Graphen für verschiedene Startknoten.
#### 3.3 Dijkstra-Algorithmus ausführen
Führt den Dijkstra-Algorithmus für jeden Graphen aus und speichert die Ergebnisse in einer CSV-Datei.
#### 3.4 Graphen visualisieren
Erstellt Graphen für jeden Startknoten und visualisiert die kürzesten Pfade.
#### 3.5 Koordinaten speichern
Speichert die Koordinaten der Graphenknoten in einer CSV-Datei.
### 4. Nachverarbeitung und Abschluss
#### 4.1 save_coordinates_to_csv(coordinates, filename)
Speichert die Koordinaten der Graphenknoten in einer CSV-Datei.
#### 4.2 Status aktualisieren
Aktualisiert den Status und startet das Skript "A_star.py" nach erfolgreichem Abschluss.
## Verwendung
Führen Sie das Skript aus.
Betrachten Sie die Bilder der kürzesten Wege im Ordner "render_images".
Die Koordinaten der Graphenknoten sind in der Datei "node_coordinates.csv" verfügbar.