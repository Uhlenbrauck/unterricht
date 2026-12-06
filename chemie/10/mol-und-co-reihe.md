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
| Start, Zehnerpotenzen | `#schritt0` | gebaut |
| 1 Teilchen wiegen (u, Molekül/Formeleinheit, Teilchenwaage) | `#schritt1` | gebaut |
| 2 Mol (N = n · N_A, Diagramm, Umstell-Trainer) | `#schritt2` | gebaut |
| 3 Molare Masse (m = n · M, Herleitung M = N_A · m(Teilchen), Rechenschema) | `#schritt3` | gebaut |
| 4 Konzentrationen, Verdünnungsreihe | `#schritt4` | folgt |
| 5 Neutralisation und Salzbildung | `#schritt5` | folgt |
| 6 Titration | `#schritt6` | folgt |
| 7 Produkt | `#schritt7` | folgt |
| Formelkarte | `#formeln` | gebaut |

- Fortschritt (Wirkstoff, Checkpoint-Ergebnisse, Formelkarte) in `localStorage` des iPads, Schlüssel `molco-v1`.
- `?lehrer` schaltet alle Schritte frei.
- Beispielangaben zu Tabletten ohne Markennamen: 680 mg CaCO₃, 400 mg Mg(OH)₂, 1000 mg NaHCO₃ (Natron-Portion).

## Fachliche Entscheidungen

- 1 u = 1/12 der Masse eines C-12-Atoms (nicht über Wasserstoff hergeleitet).
- N_A als Größe mit Einheit mol⁻¹; n (Stoffmenge, mol) und N (Teilchenzahl, ohne Einheit) streng getrennt.
- Salze: „Formeleinheit“ statt „Molekül“. Didaktische Reduktion: Elektronenmasse bei Ionen vernachlässigt.
- Atommassen gerundet wie im Schul-PSE (Mg 24,3; Cl 35,5; Ca 40,1; S 32,1; Ni 58,7).
