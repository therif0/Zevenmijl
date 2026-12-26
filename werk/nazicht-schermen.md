# Nazicht van alle schermen: wat doen we ermee?

**Status:** voorstel (26/12/2026), wacht op de keuze van de ontwikkelaar. Er wordt pas gebouwd na "actie".

## Waarom
De ontwikkelaar (26/12) liet de ontwerper van de website alle 233 schermen van 1.77.0 bekijken: is dit één programma, en vindt een kind of ouder de weg?
Het antwoord: ja, op 2 plaatsen na (*Meten*, en de vragen in stappen bij Taal en Frans). Er kwamen 30 punten en 8 vragen. Elk punt is hieronder naast de code gelegd.

## Voorstel: 4 versies

### A · 1.77.2: waar iemand vastloopt of iets verkeerds leest
| Punt | Wat | Nagekeken |
|---|---|---|
| 1 | Een toets inleveren: ←→ en Enter met *naar vraag …* al gekozen. Zijn er lege vragen, dan nog één keer vragen. | klopt: `2` levert meteen in |
| 3 | *een licentiesleutel invoeren* gaat meteen naar het vak voor de sleutel. | klopt |
| 4 | Vraagstuk: *A = antwoorden* in de onderbalk. De melding *Tab = verder naar het plan* wordt *↓*. | klopt: Tab gaat naar het klad, ↓ naar het plan |
| vraag 6 | Het maatje zegt *De noemer blijft!* ook bij 3/4 + 2/3. Bij verschillende noemers wordt dat *Eerst gelijknamig!* | klopt, en het is een verkeerde tip |
| 25 | Een kladregel die te lang is, gaat verder op de volgende rij. In de kast schuift het aantal op. | klopt |
| 16, 26, 29, 30 | *Alles is juist!* niet in het groen; *vol* alleen noemen als het kan; *Niet erg!*; *demoklas* en *Sterrenogen*. | klopt |

### B · 1.78.0: één programma
| Punt | Wat | Nagekeken |
|---|---|---|
| 5, 6 | *Meten* krijgt dezelfde vakken als elke andere vraag (Tip, Leerstof, *Wat ging er mis?*). De tabel blijft, in het vak Vraag. Wat je moet doen, staat overal oranje op de band, ook bij stappen. | klopt: *Meten* tekent nog zijn eigen scherm |
| 14 | Geen klad gemaakt? Dan geen vak *Jouw klad*. | klopt |
| 12 | ✔ of ✘ staat altijd onder de vraag. | klopt; eerst een schets van de vraagstukken |
| 24 | Een leestekst vult eerst het vak, dan pas een nieuwe bladzijde. | klopt |

### C · 1.79.0: woorden en toetsen
| Punt | Wat | Nagekeken |
|---|---|---|
| 8 | Kijkt Enter je antwoord na, dan heet het overal *nakijken*. | klopt: 6 namen in de code |
| 9, 10 | Een toets in een rand staat ook in de onderbalk, en Esc staat er altijd, als laatste. | klopt |
| 11 | Zeg wat er gebeurt: *in het Nederlands*, *60 seconden*, *zonder stappen*. | klopt |
| 7 | Wat gekozen is, is overal zwart op geel. | klopt |
| 18, 19, 20, 28 | *code* in plaats van *ID*; *Overhoring* blijft overal *Overhoring*; de pin van de ouder heet *stopcode*; een voorbeeld in plaats van 7 keer dezelfde zin. | klopt |

### D · 1.80.0: voor de ouder
| Punt | Wat | Nagekeken |
|---|---|---|
| 21 | Het rapport begint met naam, periode en samenvatting; de voorstellen komen daarna. | klopt |
| vraag 3 | *actieve tijd* wordt *tijd aan de vragen*, *Samen* wordt *programma open*. | het zijn 2 verschillende metingen, en de namen zeggen dat niet |
| 17 | Bij het welkom: achter een vinkje wat het betekent, en *1 van 2*. | klopt |
| 22, 23 | Minder geel; lichtgrijze balken in het thema blauw-geel. | klopt |
| vraag 4, 8 | *winkel nog 5 min open*; bij het dagboek ook ←→ en Enter. | klopt |

## Niet doen
- **Punt 2 (onzichtbare invulvakken) is geen fout van het programma.** Elk leeg vak heeft een lijn eronder en een knipperende cursor. Het programma dat de schermafdrukken
  maakt, liet die lijn weg. Dat is hersteld in 1.77.1, ook voor de afdruk bij een melding (F12).
- **Punt 7, alles met letters:** ei/ij, `<` en `>`, of *scherp* en *recht* typt een kind gewoon. Een letter ervoor is een omweg.
- **Punt 12, een ✘ bij *Bijna!*:** het `!` is bewust. Bijna juist is nog niet fout, en het symbool zegt dat ook wie geen kleuren ziet.
- **Punt 11, een andere toets voor *Speel*:** het woord staat erbij; wie de S kent, moet niet opnieuw leren.

## Vragen voor de ontwikkelaar
1. **Punt 13: de seconden en *Vandaag: 0/1 juist* na een fout.** Aanbeveling: *Vandaag* pas tonen in het resultaat, en seconden alleen bij Snelrekenen.
2. **Vraag 5: *Pakje onderweg: 0/10 juiste antwoorden*.** Aanbeveling: laten staan. Er loopt geen klok, een kind verliest niets, en één reeks volstaat ongeveer.
3. **Punt 15: de leerstof past soms niet bij de vraag.** Aanbeveling: eerst tellen bij welke soorten vragen dat zo is, dan een eigen voorstel.
4. **Punt 27: 2000030 of 2 000 030.** Aanbeveling: overal met een spatie waar het programma een getal toont, behalve waar het kind net een getal moet leren schrijven.
