# Chemie 10 – Mol & Co („Wenn der Magen saurer wird“)

Absprachen zum Lernpfad `mol-und-co.html`. Schließt an Plan 2 und Diagnosetest 2 der Reihe
Säuren und Basen an (`saeuren-basen-reihe.md`).

## Rahmen

- Grundlage: alter Lernzirkel „Mol & Co“ (Krause/Kienast). **Fremdes Material:** Texte und Grafiken
  sind neu geschrieben, nur Reihenfolge und Ideen (Paar, Dutzend, Mol; Steigungsdiagramme) übernommen.
- KLP G9, IF 9: Stoffmenge, Stoffmengenkonzentration, Neutralisation und Salzbildung, pH über
  Verdünnungen, Hypothese aus Rechnung experimentell prüfen (E3/E4), Neutralisation auf Teilchenebene
  als digitale Präsentation gestalten (E6/K3), B1/B3.
- Kontext: Antazida gegen Sodbrennen. Wirkstoffe CaCO₃, Mg(OH)₂, NaHCO₃ (Mg(OH)₂ in der Sammlung „vermutlich“).
- **Schwerpunkt Formeln** (Kai unterrichtet die Klasse auch in Mathe): alle Formeln als Proportionalität
  (Konstante = Steigung), Umstellen per Äquivalenzumformung (kein Formeldreieck), **Herleitung, wenn
  mehrere Formeln kombiniert werden**.
- Erarbeitung und Versuche zu zweit, **Checkpoints allein**. Ampel ab 80 % grün, ab 50 % gelb;
  Gelb oder Grün schaltet den nächsten Schritt frei, bei Rot Hilfe und neue Zahlen.
- Titration heißt Titration (Luer-Lock-Spritzen, erst rechnen, dann prüfen), Hinweis auf die Oberstufe.
- Gase (molares Volumen) nur als Sprinteraufgabe, nicht im KLP.
- Abschluss: Pflichtkern (Rechnung, Messung, Animation der Neutralisation in freier Form: PowerPoint
  „Morphen“, Stop-Motion oder KI mit Prüfung) und Wahlprodukt (Erklärvideo, Excel-Rechner, Faktencheck).
  Online-Abschlusstest, wenn die Zeit reicht.
- Planungsentwurf und fachliche Durchsicht des alten Materials liegen in Kais Docs (nicht im Repo).

## Stand des Lernpfads

| Schritt | Sprungziel | Stand |
|---|---|---|
| Start, Zehnerpotenzen, Fall und Vermutung | `#schritt0` | gebaut |
| 1 Teilchen wiegen (u, Molekül/Formeleinheit, Teilchenwaage) | `#schritt1` | gebaut |
| 2 Mol (N = n · N_A, Diagramm, Umstell-Trainer) | `#schritt2` | gebaut |
| 3 Molare Masse (m = n · M, Herleitung M = N_A · m(Teilchen), Rechenschema) | `#schritt3` | gebaut |
| 4 Konzentrationen (n = c · V, m = c · V · M, c₁V₁ = c₂V₂, V1 Verdünnungsreihe, pH ohne Logarithmus) | `#schritt4` | gebaut 14.12. |
| 5 Neutralisation und Salzbildung (Teilchenmodell, Gleichungen mit z, V1 Vorversuch, Formel 6, pro Gramm, Bewertung) | `#schritt5` | gebaut 14.12. |
| 6 Titration (Vorhersage, V1 Titration 100 mg mit HCl 0,5 mol/l, Abweichung, Rückrechnung) | `#schritt6` | gebaut 14.12. |
| 7 Produkt (Pflichtkern, Teilchensatz als PNG, Checkliste, Wahlprodukt, Vorstellung) | `#schritt7` | gebaut 14.12. |
| Formelkarte | `#formeln` | gebaut |

- Fortschritt (Wirkstoff, Checkpoint-Ergebnisse, Formelkarte) in `localStorage` des iPads, Schlüssel `molco-v1`.
- `?lehrer` schaltet alle Schritte frei.
- Beispielangaben zu Tabletten ohne Markennamen: 680 mg CaCO₃, 400 mg Mg(OH)₂, 1000 mg NaHCO₃ (Natron-Portion).

## Didaktische Entscheidungen (Recherche 6.12., mit Kai abgestimmt)

- **Schritt 2 langsam in fünf Abschnitten** mit je einer Zwischenfrage („Kurz geprüft“):
  2.1 Zählen durch Wiegen (Alltagsdinge, Mini-Versuch mit gleichartigen Kleinteilen vom Pult), 2.2 Atome zählen durch Wiegen
  (N = m(Portion) : m(Teilchen)), 2.3 Bündeln: das Mol (und warum 6,02 · 10²³: 12 g C enthalten 1 mol Atome),
  2.4 Stoffmenge mit Sprachregeln, 2.5 N_A als Umrechnungsfaktor (N = n · N_A).
  Vorbilder: ETH-Leitprogramm Stöchiometrie (Abzählen durch Wiegen), LEIFIchemie „Wiegen statt Zählen“.
- **Sprachregeln** nach Pekdağ & Azizoğlu (2013, Chem. Educ. Res. Pract. 14, 117–129): hinter „mol“ immer das Teilchen,
  „Stoffmenge“ statt „Anzahl der Mole“, n nie mit m oder N gleichsetzen; N_A als Proportionalitätsfaktor, nicht als Definition.
- **Molare Masse nicht über die Steigung eingeführt** (Messreihe wäre aus M berechnet, also zirkulär), sondern als
  „Masse von einem Mol“ hergeleitet aus m = N · m(Teilchen) und N = n · N_A; danach Dreisatz-Tabelle und m = n · M.
  Steigung nur noch als aufklappbarer „Mathe-Blick“.
- **Hilfen** unter jedem Abschnitt aufklappbar: „Hier nochmal einfach erklärt“ und „Beispiel Schritt für Schritt“
  (andere Zahlen als in der Übung). In Checkpoints Hilfe erst nach dem Prüfen.
- **TI-Nspire CAS (App):** Zehnerpotenzen mit der Taste 10^□ (so tippen die S meist), beim Teilen Bruch-Vorlage oder Klammern; EE als sichere Alternative; `solve()` nur zur Kontrolle, umgestellt wird von Hand.
- **Offen:** Verweis auf die Einheit zur Elektronegativität bei „Molekül oder Formeleinheit“ (Kai liefert die Stelle;
  Platzhalter als Kommentar in Schritt 1).

## Fachliche Entscheidungen

- 1 u = 1/12 der Masse eines C-12-Atoms (nicht über Wasserstoff hergeleitet).
- N_A als Größe mit Einheit mol⁻¹; n (Stoffmenge, mol) und N (Teilchenzahl, ohne Einheit) streng getrennt.
- Salze: „Formeleinheit“ statt „Molekül“. Didaktische Reduktion: Elektronenmasse bei Ionen vernachlässigt.
- Atommassen gerundet wie im Schul-PSE (Mg 24,3; Cl 35,5; Ca 40,1; S 32,1; Ni 58,7).

## Seitenaufbau nach dem Vorbild von lncu.de (6.12., mit Kai abgestimmt)

Kontext als Rahmen (wie bei lncu: Fall am Anfang, Rückbezug in jedem Schritt, Fachabschnitte sachlich).
Bausteine pro Schritt, Reihenfolge:

1. **Kopf:** Pfad, Titel, **Leitfrage** zur Tablette, **Fall** als Sprechblase (Figur „Mira“, eigene Zeichnung).
2. Fachabschnitte mit Hilfen und „Kurz geprüft“ wie bisher. **Merksätze eingeklappt** („erst öffnen, wenn du …“),
   wo sie eine Aufgabe zusammenfassen (Teilchenwaage, 2.3). Info-Kästen und Formeln bleiben offen bzw. erscheinen nach dem Prüfen.
3. **Zurück zur Tablette:** Rechnung zum eigenen Wirkstoff mit ✓/✗ (S0 Vermutung, S1 Teilchenmasse in u und g,
   S2 Teilchenzahl in der Tablette, S3 Stoffmenge in mmol und Vergleich mit S2), dazu der Portfolio-Auftrag.
4. **Danach kann ich …** (Selbsteinschätzung vor dem Checkpoint), dann **Checkpoint**.
5. **Weitergedacht** für Schnelle (S0 Beipackzettel, S1 Wassertropfen, S2 Mol Sandkörner auf Deutschland ≈ 1,7 km,
   S3 Stoffmenge pro Gramm aller Wirkstoffe).
6. **Wie es weitergeht** (Überleitung), Navigation.
7. **Die Idee dahinter** nur mit `?lehrer`: Reiter Ziele, Ablauf, Stolperstellen.

Die Vermutung aus dem Start („Welcher Wirkstoff schafft pro Gramm am meisten Säure?“) wird in Schritt 5–7 rechnerisch
und mit der Titration geprüft (E3/E4). Archiv-Material von lncu dazu: Antazida-AB (archiv.lncu.de/inhalt/207.html),
Laugenbrezel-Titration (archiv.lncu.de/inhalt/342.html), nur als Anregung, Texte eigen.

### Überarbeitung 7.12. (nach Kais lncu-Screenshots)

- **Übersicht** als Startbildschirm (`#uebersicht`, auch ohne Hash): Liste der Schritte mit Nummer, Titel, Untertitel,
  Symbolen (Aufgaben, Versuch, Formel) und Checkpoint-Status. `#schritt0` usw. bleiben gültig.
- **Kopf zentriert:** Pager ‹ Schritt n von 7 ›, Titel, Untertitel, Knöpfe „Die Idee dahinter“ (nur `?lehrer`, klappt auf) und „Drucken“.
- **Dialog zweier Figuren:** Mira fragt (Fall), Ole erklärt „Was wir schon kennen“ (eigene Zeichnungen).
- **Bausteine gekennzeichnet:** M1, M2 … für Material (Nummerierung pro Schritt), V1 … für Versuche,
  Aufgaben in orange umrandetem Kasten mit fortlaufender Nummer pro Schritt (statt „Kurz geprüft“).
- **Versuche als V-Kasten im Lernpfad** (Kai 7.12.): Material, Chemikalien (GHS), Sicherheitshinweis, Entsorgen,
  Durchführung mit eigener Skizze, Auswertungstabelle mit Rechenkontrolle. Keine separate AB-Seite.
  Erster V-Kasten: Schritt 2, V1 „Kleinteile zählen, ohne zu zählen“ (15.12. umgestellt von Büroklammern auf Material vom Pult).
- Gestaltung eigenständig (eigene Farben, Figuren, Icons), nur der Aufbau ist an lncu.de angelehnt; Vermerk in „Die Idee dahinter“.
- Spritzen bei Kai: 10, 20, 30, 60, 100 ml, Verbinder, Rückschlagventile, Dreiwegehähne; 1-ml-Spritzen bestellt.

## Schritte 4–7 (14.12.): Annahmen, noch nicht erprobt

- **Waage auf 0,01 g** vorhanden (für 100 mg Probe in Schritt 6).
- **Salzsäure 0,1 mol/l** für Verdünnungsreihe (Schritt 4) und Vorversuch (Schritt 5), **0,5 mol/l** als Maßlösung (Schritt 6).
  GHS05 (H290) angenommen, mit dem Sicherheitsdatenblatt der Sammlung abgleichen.
- **Indikator Methylorange** (Umschlag pH 3,1–4,4; CO₂ verfälscht nicht). Phenolphthalein und Bromthymolblau ungeeignet.
  Für die Verdünnungsreihe Universalindikator-Papier.
- **Erwartete Verbräuche** für 100 mg Reinstoff mit HCl 0,5 mol/l: Mg(OH)₂ 6,9 ml, CaCO₃ 4,0 ml, NaHCO₃ 2,4 ml.
  Mg(OH)₂ löst sich langsam (Wartezeit 20 s pro Portion). Mengen **nicht erprobt**.
- Pro Tablette mit Modell-Magensaft 0,1 mol/l: CaCO₃ 680 mg → 136 ml, Mg(OH)₂ 400 mg → 137 ml, NaHCO₃ 1000 mg → 119 ml
  (alle > 100 ml, „Zurück zur Tablette“ in Schritt 5 erwartet „reicht“).
- 1-ml-Spritzen (bestellt) für Verdünnung und Ende der Titration.
- Formelkarte: Formel 3 n = c · V, 4 m = c · V · M, 5 c₁V₁ = c₂V₂, 6 V(Säure) = z · m : (M · c).
- Teilchen im Modell: Ionen als Kreise mit Ladung, Wasser blaues Dreieck, CO₂ graues Sechseck; Lösungsmittel-Wasser nicht gezeichnet.
- Excel-Vorlage für den Rechner (Wahlprodukt) noch offen.

## Fortschrittscode (15.12.)

Fortschritt liegt nur im Browser des Geräts. Deshalb gibt es nach jedem geschafften Checkpoint (Gelb/Grün) einen
Fortschrittscode wie `3G-WNX4`: Schritt des letzten Checkpoints, bis zu dem alle geschafft sind, `G` grün / `Y` gelb,
vier Prüfzeichen (enthalten auch den Wirkstoff). Der Code steht im Checkpoint-Ergebnis und auf der Checkpoint-Karte.
In der Übersicht unter „Weiterarbeiten mit Fortschrittscode“ eingeben: Schritte bis dahin frei, Wirkstoff und Formelkarte
werden übernommen, frühere Checkpoints erscheinen gelb. Schützt nur gegen Raten, nicht gegen Abschreiben fremder Codes.
