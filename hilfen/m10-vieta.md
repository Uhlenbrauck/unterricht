---
fach: Mathe
klasse: 10
ab: AB 16
thema: Der Satz von Vieta
---

# m10-vieta-1a-1
aufgabe: 1a
art: Hilfekarte 1

Stelle zu jeder Zeile zuerst die faktorisierte Form auf, wie auf AB 15. Beispiel für die Lösungen $2$ und $6$:

$$(x - 2) \cdot (x - 6) = 0$$

Multipliziere aus: Jeder Summand der ersten Klammer wird mit jedem Summanden der zweiten Klammer multipliziert. Fasse dann die Terme mit $x$ zusammen.

$p$ ist die Zahl vor $x$, $q$ die Zahl ohne $x$, jeweils **mit Vorzeichen**.

Wenn das Ausmultiplizieren noch hakt: [Hilfekarte zum Ausmultiplizieren](../m10-ausm-ha-1/)

# m10-vieta-1a-2
aufgabe: 1a
art: Hilfekarte 2

Für die Lösungen $2$ und $6$ ergibt sich:

$$(x - 2) \cdot (x - 6) = x^2 - 6 \cdot x - 2 \cdot x + 12 = x^2 - 8 \cdot x + 12$$

Also ist $p = -8$ und $q = 12$.

Bei $x_1 = 0$ lautet die erste Klammer einfach $x$. Bei $x_1 = \frac{1}{2}$ rechnest du mit dem Bruch wie mit einer ganzen Zahl, z. B. $-\frac{1}{2} \cdot 2 = -1$.

# m10-vieta-1b-1
aufgabe: 1b
art: Hilfekarte 1

Vergleiche in jeder Zeile die Spalte $x_1 + x_2$ mit der Spalte $p$. Achte zuerst auf die Beträge, dann auf die Vorzeichen.

Vergleiche danach die Spalte $x_1 \cdot x_2$ mit der Spalte $q$.

# m10-vieta-1b-2
aufgabe: 1b
art: Hilfekarte 2

In jeder Zeile hat $x_1 + x_2$ denselben Betrag wie $p$, aber das umgekehrte Vorzeichen. $x_1 \cdot x_2$ ist genau $q$.

Schreibe deine Vermutung als zwei Gleichungen auf:

$$x_1 + x_2 = \ldots \qquad x_1 \cdot x_2 = \ldots$$

# m10-vieta-2a-1
aufgabe: 2a
art: Hilfekarte 1

Multipliziere wie bei Zahlen: Jeder Summand der ersten Klammer wird mit jedem Summanden der zweiten Klammer multipliziert. $x_1$ und $x_2$ behandelst du wie Zahlen, die du nur noch nicht kennst.

$$(x - x_1) \cdot (x - x_2) = x \cdot x + x \cdot (-x_2) + \ldots$$

Ergänze die beiden fehlenden Produkte.

# m10-vieta-2a-2
aufgabe: 2a
art: Hilfekarte 2

Ausmultipliziert ergibt sich:

$$(x - x_1) \cdot (x - x_2) = x^2 - x_2 \cdot x - x_1 \cdot x + x_1 \cdot x_2$$

In der Mitte stehen zwei Terme mit $x$. Klammere bei ihnen $x$ aus, so wie du $-2 \cdot x - 6 \cdot x = -(2 + 6) \cdot x$ rechnest.

# m10-vieta-2b-1
aufgabe: 2b
art: Hilfekarte 1

Nach dem Zusammenfassen erhältst du:

$$(x - x_1) \cdot (x - x_2) = x^2 - (x_1 + x_2) \cdot x + x_1 \cdot x_2$$

Schreibe die Normalform $x^2 + p \cdot x + q$ direkt darunter. Vergleiche Stück für Stück: Was steht an der Stelle von $p$, was an der Stelle von $q$?

# m10-vieta-merke-l
aufgabe: Merke
art: Lösung

**Satz von Vieta**

Hat die Gleichung $x^2 + p \cdot x + q = 0$ die Lösungen $x_1$ und $x_2$, dann gilt:

$$x_1 + x_2 = -p \qquad x_1 \cdot x_2 = q$$

Achtung: Der Satz gilt nur für die **Normalform** (vor $x^2$ steht 1). Hat die Gleichung nur eine Lösung, setzt man $x_1 = x_2$.

Vergleiche mit deinem Merkkasten und verbessere ihn, falls nötig.

# m10-vieta-3b-1
aufgabe: 3b
art: Hilfekarte 1

Suche zuerst alle Zahlenpaare, deren Produkt $q$ ist. Ist $q$ positiv, haben beide Zahlen dasselbe Vorzeichen. Ist $q$ negativ, haben sie verschiedene Vorzeichen.

Prüfe dann, bei welchem Paar die Summe $-p$ ergibt.

Beispiel: $x^2 - 9 \cdot x + 14 = 0$. Das Produkt soll $14$ sein, die Summe $9$. Die Paare sind $1$ und $14$, $2$ und $7$ sowie $-1$ und $-14$, $-2$ und $-7$. Nur bei $2$ und $7$ ist die Summe $9$, also $x = 2 \lor x = 7$.

# m10-vieta-3d-1
aufgabe: 3d
art: Hilfekarte 1

Du kennst eine Lösung und eine der beiden Zahlen $p$ oder $q$.

- Ist $q$ bekannt, bestimme die zweite Lösung mit $x_1 \cdot x_2 = q$.
- Ist $p$ bekannt, bestimme die zweite Lösung mit $x_1 + x_2 = -p$.

Mit beiden Lösungen bestimmst du dann die fehlende Zahl.

# m10-vieta-3d-2
aufgabe: 3d
art: Hilfekarte 2

Beispiel (1): $q = 12$ und $x_1 = 3$.

$$3 \cdot x_2 = 12 \quad \Rightarrow \quad x_2 = 4$$

$$x_1 + x_2 = 3 + 4 = 7 = -p \quad \Rightarrow \quad p = -7$$

Gehe bei (2) und (3) genauso vor. Achte bei $-p$ auf das Vorzeichen.
