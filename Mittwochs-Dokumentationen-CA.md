# Protokoll Creature Animation

## Treffen 11.05.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
* Carsten
* Jan 
* Jannik
* Niklas 
* Nils

### Besprechung von den letzten Themen
#### Unity Walker
* Walker läuft
* 30 Mio durchläufe im Default
    * Könnten mehr sein
    * ![](https://media.discordapp.net/attachments/971782228524802118/973957213599186965/unknown.png?width=1574&height=905)
* Timescale als Command Line Argument, laut Entwicklern mit 1-100 ähnlich gute Ergebnisse -> schnellere Physik mit ggf. minimalen Fehlern
* Default Walker Skript könnte mit anpassen auch schon in die Richtung gehen, wo die PG hin will (ist sehr Modular)
    * Wir müssen gucken, wie wir mit generieten Agent-Skripten umgehen wollen (Transforms von Armen, Beine nicht hardcoden )
* versteckter Oriantation Cube in der Creature-Mitte stabiliziert Training laut Unity-ML-Framework

#### Unreal
* Wir werden Joints haben
* Es gibt ein ML Agents: https://github.com/krumiaa/MindMaker
* Gute Doku aber kein ML
* Unreal ist schneller
    * Aber die gesteigerte Komplexität und third-party Programme scheinen sich nicht zu lohnen

#### Godot 
* Nutzt auch Joints 
* Vor allem IK und keine direkte Verwendung von Joints
* 3D Engine nicht ausgreift
    * Keine guten Argumente -> Abgelehnt


## Neue Fragen
* Wie sehr wollen wir generalisieren
* Wie verhindern wir lustige Bewegungen
* Vorwissen einbeziehen (Grundsätzliche Animationen) (vgl. https://www.researchgate.net/publication/355432108_Character_Animation_Using_Reinforcement_Learning_and_Imitation_Learning_Algorithms)

## Aufgaben bis nächste
* Nils und Niklas ML-Agents mit Walker einrichten/zum laufen bekommen
* Rest: Eigenes ML-Agents Project hochziehen
* [Reusable Skills Paper](https://arxiv.org/abs/2205.01906) angucken

## Besprechung mit anderer Gruppe / mit allen
* Art der Generalisierung
    * Ein Knopf -> Generierung einer Creature + automatisches Trainieren des Bewegungsmusters
        * eine Agent Klasse, die mit verschiedenen Creatures funktioniert
    * Anpassung der Agent Klasse an spezielle, vorher generierte Creatures
* Struktur einer Creature
    * Wie die Walker Klasse / das Walker GameObject nur generalisierter
        * Dynamische Strukturen für Arme / Beine / etc.
</details>

## Treffen 18.05.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Animator
* - [x] Carsten
* - [x] Jan
* - [x] Jannik
* - [x] Niklas
* - [x] Nils


### Besprechung von den letzten Themen
* ML-Agents Walker ohne Fall Constraint
    * Back Heavy, Bewegung auf dem Rücken funktioniert
* LiDo Training
    * ML-Agents Checkpoints
* Observations
    * Was muss alles in eine Observation
    * Weitere Sensoren außer Vektoren
* Reusable Skills Paper
    * Imitation Learning nicht möglich, fehlende Bewegungsdaten
    * Low Level Skills mit klassischen Methoden lernen
    * High Level Ideen evtl. aus Paper übernehmen -> Transitions zwischen verschiedenen Skills, Kombination von Skills um eine Aufgabe zu lösen


## Neue Fragen 
### Intern
* Skills -> verschiedene Skills für einen Agenten lernen und kombinieren
### Extern - Besprechung mit anderer Gruppe
* Wichtig: Wie sieht es mit einer Beispiel Creature aus?
    * Tag / Name System -> Bestandteile müssen identifizierbar sein
    * Masse an bestimmten Stellen
    * Sind Achsen bereits eingeschränkt
* Wie sieht das Spiel aus?
    * Schaden System ggf.
    * Grundsätzliche Features, die wichtig für das Training sind

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* Unity Projekt Setup
    * Verschiedene Scenes mit Trainingsumgebungen für verschiedene Skills anfangen
* Unity Sensoren angucken & Fähigkeiten analysieren
* Interessante Skills überlegen
* LiDo angucken & ausprobieren
### Langfristig
* Kombination verschiedener Skills
</details>


## Treffen 01.06.2022
<details>
<summary> Protokoll </summary>
# Protokoll

## Treffen 01.06.2022

### Anwesenheit:

#### Creature Animator
* - [x] Carsten
* - [x] Jan
* - [x] Jannik
* - [x] Niklas
* - [x] Nils

### Organisatorisches


### Besprechung von den letzten Themen
#### Bewegung
* Prozedural generierter Boden
* Hindernisse werden gespawned
* Dynamisch bewegtes Target
#### Angriff
* 2 Stufen
    * Basic
    * Advanced
        * Ziel bewegt sich im Kreis um Walker, damit Walker nicht laufen lernen muss
        * Wichtig: Inverse Berechnung der local coordinates
        * Nächste Ziele
            * Mit Force als Reward Trainieren
            * Ray Sensoren
#### Weitere Rechenressourcen
* Walker Resultate nutzen um Effizienz / Rechenaufwand zu zeigen
    * Multi Diskret für Effizienz

## Neue Fragen 
### Intern
* Beim Bewegungs Training weitere Observations über die Joint States hinaus?
* Features verschiedener Sensoren (z.B. Raycast)
* Variable Gegneranzahlen
### Extern - Besprechung mit anderer Gruppe
* Test Creature funktioniert so noch nicht richtig
    * hängt in der Luft
    * -> ggf. manuell bauen statt generieren
    * etwas Walker mäßiger
    * Füße fehlen
    * Arme und Beine ein Stück?

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* Bewegungsarena reparieren : Nils
* Training effizienter gestalten (testen) : Niklas
    * Multi Diskret
    * PyTorch für LiDo
* Schnittstelle mit Generation Gruppe besprechen und dokumentieren : Jan

### Langfristig
* Kombination verschiedener Skills : Carsten, Jannik
    * Barracuda

</details>

## Treffen 08.06.2022
<details>
<summary>Protokoll</summary>

## Treffen 08.06.2022

### Anwesenheit:
#### Creature Animator
* - [x] Carsten
* - [ ] Jan
* - [x] Jannik
* - [x] Niklas
* - [x] Nils

### Organisatorisches
* Platzhalter-Stichpunkt

### Besprechung von den letzten Themen
#### Effizienteres Training
* Multi Diskret
    * problematisch, hohe Genauigkeit bei kontinuierlicher Ansteuerung
    * mindestens ca. 3 Nachkommastellen -> sehr viele diskrete Aktionen
    * Interval zum Ansteuern zwischen -1 und 1 
    * mit 21 diskreten Aktionen Reward 2.5, kontinuierlich ca. 3400
    * Schritte brauchen länger als bei kontinuierlichen Aktionen, weniger Schritte nötig

#### Bewegungsarena
* immer noch minimale Bugs mit den Collidern, sollten aber erstmal egal sein
* Für Effizienz Schatten etc. deaktivieren

#### (Schnittstelle) Creature Generation
*

#### Skills Kombinieren
* Timings sind falsch
    * Academy Steps
    * -> Netzwerke funktionieren nicht richtig
* Importieren und generelles ansprechen von Netzwerk unproblematisch
* Interpolieren sollte kein Problem sein

## Neue Fragen 
### Intern
* 
### Extern - Besprechung mit anderer Gruppe
* Neue Creature 
    * viel besser, damit können wir arbeiten
    * Orientation Cube vor den Füßen?

## Aufgaben bis nächste Woche
### Kurzfristig
#### (Bis nächste Woche | 2 Wochen | 1 Monat)
* Joint Controller & Agent Integration für eigene Creatures im Rahmen der Movement Gruppe (Nils, Carsten, Jan)
    * Controller
    * Sensoren
* NeroRL anpassen (Niklas, Jannik)
    * kontinuierliche Aktionen
    * (Mehrere Umgebungen)
    * Schnittstelle für eigene Umgebungen
* Ziel bis Ende Juni: Movement trainieren mit eigenen Creatures & NeroRL
### Langfristig
* Skills kombinieren
    * erstmal etwas ausgesetzt bis der Rest läuft
</details>
