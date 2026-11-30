---
fach: Mathe
klasse: Q2 GK
ab: AB 44B
thema: Mindestens einmal – p gesucht
---

# mgk-mind-b-1
aufgabe: a)
art: Hilfekarte 1

Gegeben ist die Anzahl der Booster $n$.

Gesucht ist der Anteil der Booster mit seltener Karte. Welcher Buchstabe ist also unbekannt?

„Mindestens eine seltene Karte“ heißt: $X \ge \ldots$

# mgk-mind-b-2
aufgabe: b)
art: Hilfekarte 1

Das Gegenereignis zu „mindestens eine seltene Karte“ ist „keine seltene Karte“. Deshalb gilt:

$$P(X\ge 1)=1-P(X=0)$$

Ein einzelner Booster ist mit der Wahrscheinlichkeit $1-p$ ohne seltene Karte. Mit welcher Wahrscheinlichkeit sind **alle 5** Booster ohne seltene Karte?

# mgk-mind-b-3
aufgabe: c)
art: Hilfekarte 1

Eingabe im Calculator:

`solve(1-(1-p)^5≥0.99,p)`

Das CAS liefert eine Kommazahl als Grenze. Reicht es, wenn $p$ genau auf zwei Nachkommastellen **ab**gerundet wird?

Runde so, dass die Bedingung sicher erfüllt ist, und prüfe mit den beiden Nachbarwerten.
