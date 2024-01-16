# Dokumentation für das GUI-Skript
## Einleitung
Dieses Skript implementiert eine grafische Benutzeroberfläche (GUI) für einen Algorithmus zur Pfadfindung. Die GUI wurde mit der Bibliothek customtkinter erstellt und ermöglicht es dem Benutzer, Simulationen zu erstellen, zu laden und den Pfadfindungsalgorithmus auszuführen. Das Skript enthält auch Funktionen zum Speichern von Simulationen und Anzeigen von gerenderten Pfaden.

## Struktur des Codes
### 1. Importierte Module
customtkinter: Eine individuell angepasste Erweiterung der Tkinter-Bibliothek.
os: Funktionen zum Arbeiten mit dem Betriebssystem.
tkinter und tkinter.ttk: Grundlegende Module für die Erstellung der GUI.
datetime: Zur Verarbeitung von Datumsangaben.
shutil: Bibliothek für das Arbeiten mit Dateien und Verzeichnissen.
### 2. Variablen
base_dir: Verzeichnis des Skripts.
icon_path: Pfad zum Symbol für die GUI.
### 3. Klassen
#### 3.1 Klasse main
##### 3.1.1 __init__(self)
Initialisiert das Hauptfenster der GUI.
Setzt Titel, Größe, Symbol und Aussehen des Fensters.
Erstellt eine Instanz der logik-Klasse.
##### 3.1.2 main_menu(self)
Erstellt das Hauptmenü der GUI.
Zeigt Begrüßungstext, Schaltflächen für neue Simulationen, das Laden von Simulationen und Beenden der Anwendung an.
Zeigt Informationen zum Programmierer und den Projekt-Details an.
##### 3.1.3 main_programm(self)
Erstellt das Menü für die Konfiguration einer neuen Simulation.
Zeigt Optionen zum Einstellen der Anzahl von Punkten und Starten der Simulation an.
##### 3.1.4 main_load(self)
Erstellt das Menü zum Laden einer Simulation.
Zeigt eine Schaltfläche zum Auswählen des Pfads und zum Starten des Ladevorgangs an.
##### 3.1.5 reset_screen(self)
Löscht alle Widgets im aktuellen Fenster.
##### 3.1.6 render(self, distance_render, count)
Erstellt ein neues Fenster für die Rendering-Ansicht.
Zeigt Informationen zum Renderfortschritt an.
##### 3.1.7 help(self)
Zeigt eine Informationsmeldung mit Anweisungen zur Eingabe von Distanzen zwischen Punkten an.
##### 3.1.8 running(self)
Erstellt das Menü für den laufenden Algorithmus.
Zeigt Optionen zum Eingeben von Distanzen, Speichern, Rendern und Zurückkehren an.
##### 3.1.9 save_gui(self, distance_list, count)
Erstellt das Menü zum Speichern einer Simulation.
Zeigt Optionen zum Festlegen des Pfads, Autors und Dateinamens an.
##### 3.1.10 error_window(self)
Zeigt ein Fehlerfenster an, wenn die eingegebene Anzahl von Punkten nicht im gültigen Bereich liegt.
##### 3.1.11 get_path(self)
Zeigt einen Dialog zum Auswählen eines Pfads an und speichert den ausgewählten Pfad.
#### 3.1.12 display_rendert_path(self, result, file)
Erstellt ein neues Fenster für die Anzeige des gerenderten Pfads.
Zeigt den kürzesten Pfad und das gerenderte Bild an.
#### 3.2 Klasse logik
##### 3.2.1 __init__(self)
Initialisiert die Logikklasse.
##### 3.2.2 save_simulation(self, file_path, file_name, count, Distance_list)
Speichert eine Simulation in einer Textdatei.
Enthält Informationen zur Anzahl der Punkte, zum Erstellungsdatum, zur Bearbeitungshäufigkeit, den eingegebenen Distanzen und dem Autor.
##### 3.2.3 load_simulation(self)
(Platzhalter für zukünftige Implementierung)
Lädt eine zuvor gespeicherte Simulation.
##### 3.2.4 get_combinations(self, count)
Generiert alle möglichen Kombinationen von Punkten.
##### 3.2.5 render(self, distance_render_logik, count)
Startet den Pfadfindungsalgorithmus (Dijkstra und A*).
Rendert den kürzesten Pfad und zeigt den Fortschritt an.
## Verwendung
#### 1. Führen Sie das Skript aus.
#### 2. Verwenden Sie die Schaltflächen im Hauptmenü zum Erstellen neuer Simulationen, Laden von Simulationen oder Beenden des Programms.
#### 3. Während der Simulationseingabe können Sie Distanzen eingeben, die Simulation speichern oder den Rendervorgang starten.
