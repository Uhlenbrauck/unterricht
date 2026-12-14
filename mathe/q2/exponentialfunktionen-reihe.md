# Mathe GK Q2: Exponentialfunktionen

Letzte Reihe vor dem Abitur 2027 (KLP Sek II 2023, Grundkurs). Gekürzt aus dem früheren LK-Material
(AB 23–39), ohne Logarithmusfunktion, allgemeine Kettenregel und Funktionsscharen.
Etwa 15 Stunden e-Funktionen plus 3 Stunden sin, cos, √x und 1/x.

## Lernlandkarte

`exponentialfunktionen-karte.html` ersetzt den Advance Organizer (AB 23Z) aus dem LK.

- Der Stand steht als Konstante `STAND` im Skript der Seite: Nummer der Station, an der der Kurs gerade arbeitet.
  Alle Stationen davor gelten als erledigt, `0` heißt: noch nicht begonnen. Claude pflegt den Stand
  nach Kais Rückmeldung (eigener Branch, PR, Merge).
- Lehrermodus `?lehrer`: Knöpfe ◀ ▶ stellen den Stand auf diesem Gerät um (localStorage),
  bis der Stand im Repo nachzieht. `?stand=n` zeigt einen beliebigen Stand zur Vorschau.
- „Heute“ baut Pfeil und Kasten der aktuellen Station animiert auf.
- Kommende Stationen sind blass sichtbar (nur Titel und Graph), Formelkarte, Zettel und Erinnerungsbild erscheinen erst, wenn die Station erreicht ist.
- Optik angelehnt an Kais LK-Organizer (AB 23Z): Formelkarten, gelbe Merkzettel mit Pinnnadel, Collegeblock-Zettel, Blockpfeile.
  Graphen werden im Skript selbst gezeichnet (`PLOTS`), keine fremden Abbildungen.
- Schreibweise für Ableitungen: `f(x) = … ⇒ f′(x) = …`, nicht `(eˣ)′` (Kais Wunsch, 14.12.2026).
- Erinnerungsbilder aus den neuen ABs werden nach und nach ergänzt (Element `.bild` in der Station, Bild als data-URL).
  Station 1: Titanic-Titelseite aus AB 47 (Richmond Times-Dispatch, 16.04.1912, gemeinfrei).

## Stationen

1. Wachstum mit festem Faktor: c·aˣ
2. Graph und Parameter von c·aˣ + d
3. Die Zahl e (CAS-Schieberegler, f′ = f)
4. Ableitung von e^(mx+n)
5. Wachstum und Zerfall mit a·e^(kt)
6. Begrenztes Wachstum
7. Produktregel
8. Funktionen untersuchen (mit Globalverlauf)
9. Parameter bestimmen
10. Integrale im Kontext
11. sin, cos, √x und 1/x (mit Umkehrfunktion an der Wurzelfunktion)
