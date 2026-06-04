# TarotSolver
# Farb-Duell · Solver

Ein kleiner Browser-Solver für ein 1-gegen-1-Kartenspiel. Du sagst pro Runde nur die
**Farbe** der gegnerischen Karte an und meldest „höher / gleich / niedriger" zurück –
das Tool berechnet die optimale Karte, trackt die wahrscheinlichen Restkarten des
Gegners und führt den Spielstand.

**▶ Live spielen:** https://burningproductionx-stack.github.io/TarotSolver/

## Die Spielregeln

- 1 gegen 1, beide Spieler haben dieselben 9 Karten: **4 weiße** (ungerade: 1, 3, 5, 7)
  und **5 schwarze** (gerade: 0, 2, 4, 6, 8).
- Der Gegner legt zuerst und **zufällig** ab. Du siehst nur die **Farbe** seiner Karte,
  nicht die Zahl.
- Du legst danach eine Karte. Aufgedeckt wird nur, ob deine Zahl **höher, gleich oder
  niedriger** war. Die höhere Zahl gewinnt die Runde, gleiche Zahl = Unentschieden.
- Nach 9 Runden gewinnt, wer die meisten Runden für sich entschieden hat.

## So funktioniert der Solver

1. **Farbe** der gegnerischen Karte antippen (weiß / schwarz).
2. Die empfohlene Karte (★) legen und antippen, welche du tatsächlich gelegt hast.
3. **Ergebnis** melden: höher / gleich / niedriger.

Der Solver aktualisiert daraufhin die möglichen Restkarten des Gegners (mit
Wahrscheinlichkeiten) und schlägt die nächste optimale Karte vor.

## Technik

- Eine einzige, eigenständige `index.html` – kein Build, keine Abhängigkeiten,
  kein Backend.
- Rechenkern: vollständig gelöster Spielbaum (Expectimax über alle ~48.600 Stellungen)
  plus Bayes'sches Wahrscheinlichkeits-Tracking aus den Rückmeldungen.
- Gegen einen zufällig spielenden Gegner gewinnt die Strategie rund 61 % der Matches.

## Lokal öffnen

Einfach die `index.html` im Browser öffnen – das war's.
