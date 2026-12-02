# Journal – einfach, aber vollständig

**Regel:** Eine Zeile pro Trade, ein kurzer Block pro Tag. In 5 Minuten fertig.
Das Journal ist dafür da, deine Regeln zu **prüfen**, nicht um dich zu beurteilen.

Du hast bereits TradeZella mit Tags (seit 09.11.). Dieses Journal baut darauf auf. Die Felder lassen sich
dort als Tags und Notizen anlegen. Eine Tabelle (z. B. Google Sheets) funktioniert genauso.

---

## 1. Tagesblock (vorher, 1 Minute)

| Feld | Eintrag |
|---|---|
| Datum |  |
| News heute (Zeit + Name) |  |
| Tagesart | normal / 10:00-Daten / No-Trade (FOMC, NFP) |
| 1H-Bias | Long / Short / unklar |
| Ziel (FVG) |  |
| Hindernis |  |
| Midnight Open vs. Preis | unter / über |
| **Tagessatz** | „Ich suche …, weil …, warte auf Sweep von …, Ziel …“ |

## 2. Tagesblock (nachher, 2 Minuten)

| Feld | Eintrag |
|---|---|
| Tag lief | Continuation / Reversal / Range |
| Trades genommen | Anzahl |
| Gesehene, nicht genommene Setups | Anzahl und Grund |
| Plan eingehalten? | Ja / Nein |
| Wenn Nein: Auslöser | Gedanke / Gefühl |
| Ein Satz: Was war gut? |  |
| Ein Satz: Was ändere ich morgen? |  |
| Screenshots | Link: Vorbereitung, Entry, Ende |

---

## 3. Trade-Zeile (pro Trade, 2 Minuten)

### Basis
| Feld | Werte |
|---|---|
| Trade-ID / Datum |  |
| Symbol | ES / NQ / MES / MNQ |
| Seite | Long / Short |
| Kontrakte |  |
| Entry-Zeit / Entry-Preis |  |
| Stop-Preis / Stop in Punkten |  |
| Ziel-Preis / geplantes RR |  |
| Exit-Zeit / Exit-Preis |  |
| Exit-Grund | Ziel / Stop / Momentum-Exit / Manuell / Zwangs-Exit |
| Ergebnis | in R und in $ (nach Gebühren) |
| Haltedauer (Minuten) |  |

### Setup (Qualität des Ablaufs)
| Feld | Werte |
|---|---|
| Gesweepter Level | Asia / London / Pre-Market / PDH / PDL |
| Label | Rand-Sweep / Zonen-Reaktion |
| Entry-Modell | A: FVG-Retest / B: IFVG |
| 1H-Bias vorhanden und passt? | Ja / Nein |
| Midnight-Open-Filter erfüllt? | Ja / Nein |
| Hindernis auf dem Weg? | Nein / Ja (Ziel dort gesetzt) |
| Ziel-FVG | 15m / 1H / 4H |

### Verlauf (für den Momentum-Test)
| Feld | Werte |
|---|---|
| +1R in 5 Minuten erreicht? | Ja / Nein |
| Maximaler Gewinn in den ersten 5 Min (in R) |  |
| Maximaler Verlust (Drawdown) vor dem Ziel (in R) |  |
| Verlauf nach dem Exit | weitergelaufen / umgekehrt / seitwärts |

### Regelcheck
| Feld | Werte |
|---|---|
| Alle Sequenz-Schritte erfüllt? | Ja / Nein |
| Regel gebrochen? | Nein / Ja: welche |
| Fehler-Tag | Early Entry · Late Entry · Early Exit · gegen den Bias · Zu weit gelaufen · Kein Fehler |
| Psychologie-Tag | FOMO · Revenge · Fear of Loss · Overtrading · keiner |
| Ein Satz zum Gefühl vor dem Entry |  |

---

## 4. Verpasste Trades (kurz)

| Datum | Level | Modell | Grund fürs Auslassen | Wäre es ein Gewinner gewesen? |
|---|---|---|---|---|
|  |  |  |  |  |

---

## 5. Wochen-Check (10 Minuten, freitags)

Nur diese Zahlen:
1. Trades gesamt, Gewinner, Verlierer.
2. Ergebnis in R und in $.
3. Durchschnittliche Haltedauer.
4. Wie viele Trades hatten +1R in 5 Minuten, und was ist daraus geworden?
5. Wie viele Trades waren **regelkonform**? Ergebnis nur dieser Trades vs. alle.
6. Die zwei häufigsten Fehler- oder Psychologie-Tags.
7. Wie viele Signale hat der Midnight-Open-Filter blockiert, und wären sie Gewinner gewesen?

**Die eine Frage der Woche:** Was hat mich Geld gekostet, das mit der Regel nicht passiert wäre?

---

## 6. TradeZella-Tags (Vorschlag, passend zu deinen bestehenden)

Bestehende Tags bleiben (Entry-Timeframe, Liquidity/Target, Execution Error, Psychologie).
Neu kommen dazu:

| Kategorie | Tags |
|---|---|
| Entry-Modell | FVG-Retest · IFVG |
| Gesweepter Level | Asia · London · Pre-Market · PDH · PDL |
| Filter | MO ok · MO blockiert |
| Pfad | Hindernis ja · Hindernis nein |
| Momentum | +1R in 5 Min · kein +1R |
| Fehler (zusätzlich) | gegen den Bias · zu weit gelaufen |

Wichtig sind außerdem **Stop-Preis** und **Ziel** bei jedem Trade. In deinen Daten fehlen sie bisher fast überall,
deshalb konnte ich kein R berechnen.

---

## 7. Optionale Tabelle (Spalten zum Kopieren)

```
Datum;Symbol;Seite;Kontrakte;Entry_Zeit;Entry;Stop;Ziel;Exit_Zeit;Exit;Exit_Grund;R;USD;Haltedauer_min;Level;Label;Modell;Bias_ok;MO_ok;Hindernis;Ziel_TF;Plus1R_5min;MFE_5min_R;MAE_R;Sequenz_ok;Regel_gebrochen;Fehler;Psychologie;Gefuehl
```
