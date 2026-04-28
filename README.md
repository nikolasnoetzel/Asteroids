# Asteroids

Eine Browser-Neuauflage des Atari-Klassikers von 1979 — Vektor-Look, Wraparound-Spielfeld, splittbare Asteroiden, UFOs, Hyperspace, und ab Level 3 zusätzlich Panzer mit grösseren und schnelleren Geschossen.

Komplett in einer einzigen `index.html` umgesetzt: HTML5 Canvas zum Zeichnen, Web Audio API für die Sounds. Keine Abhängigkeiten, kein Build, läuft offline.

## Spielen

Einfach `index.html` im Browser öffnen — oder online unter der GitHub-Pages-URL des Projekts.

## Steuerung

| Taste | Aktion |
| --- | --- |
| ← / → | Schiff drehen |
| ↑ | Schub |
| Leertaste | Schiessen |
| Shift | Hyperspace (zufälliger Sprung, ~10% Risiko) |
| P | Pause |

## Punkte

| Ziel | Punkte |
| --- | --- |
| Grosser Asteroid | 20 |
| Mittlerer Asteroid | 50 |
| Kleiner Asteroid | 100 |
| Grosses UFO | 200 |
| Kleines UFO | 1000 |
| Panzer (ab Level 3) | 750 |

Alle 10 000 Punkte gibt es ein Extraleben. Der Highscore wird im Browser gespeichert.
