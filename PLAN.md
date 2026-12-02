# Gesamtplan – von der Idee zum fertigen System

Dieser Plan beschreibt alles, was gebaut wird, in welcher Reihenfolge, und wie wir prüfen, ob es
funktioniert. **Pine Script kommt ganz am Ende.** Die Regeln stehen in `REGELWERK.md`.

---

## 1. Das System auf einer Seite

```
VORHER (ab 08:00)        RICHTUNG            SETUP                 ENTRY                 DANACH
Levels zeichnen    →   1H-BOS = Bias   →   Rand-Level wird   →   Modell A: FVG-Retest  →  Stop hinter Sweep
News prüfen            Ziel-FVG finden      gesweept                Modell B: IFVG          Ziel = Hindernis/Ziel
Midnight-Open-Filter   Hindernis prüfen     + Reaktion              (Fenster 10:00–11:00)   5-Min-Test (+1R)
                                                                                           Ende des Tages
```

**Prinzip:** Die Richtung ist vorher klar. Danach wartest du auf einen Ablauf, der immer gleich aussieht.
Fehlt ein Schritt, gibt es keinen Trade.

---

## 2. Lieferobjekte und Reihenfolge

| # | Was | Datei | Status |
|---|---|---|---|
| 1 | Regelwerk (inkl. IFVG) | `REGELWERK.md` | v1.2 steht, wird nach deinem Feedback angepasst |
| 2 | Gesamtplan | `PLAN.md` | dieses Dokument |
| 3 | Täglicher Plan (Zeichnen und Orientierung) | `TAGESPLAN.md` | fertig zur Prüfung |
| 4 | Einfaches Journal | `JOURNAL.md` | fertig zur Prüfung |
| 5 | TradingView-Indikator (Pine v6) | `indicator.pine` | **ganz am Ende** |
| 6 | Strategy-Version zum Testen | `strategy.pine` | nach dem Indikator |
| 7 | Prüfung und Forward-Test | in `JOURNAL.md` + TradeZella | nach 5 und 6 |

---

## 3. Architektur des Indikators (Plan, noch kein Code)

Jedes Modul macht genau eine Sache. So bleibt der Code überprüfbar.

| Modul | Aufgabe | Daten / Logik |
|---|---|---|
| **M1 Sessions und Levels** | Asia, London, Pre-Market (08:00–09:30), PDH/PDL (bis 18:00), Midnight Open zeichnen | Zeitfenster in `America/New_York`, Hoch/Tief je Fenster |
| **M2 Bias** | Letzter 1H-BOS = Richtung | 1H-Swings (Pivot), Körperschluss; über `request.security` mit bestätigten Werten |
| **M3 FVG-Manager** | FVGs finden (1m, 15m, 4H), Status verfolgen: offen / erledigt / verletzt | Arrays, 3-Kerzen-Regel, Statuswechsel bei Körperschluss |
| **M4 Ziel und Hindernis** | Ziel-FVG (≥15m, sonst 4H) und große Gegen-FVGs auf dem Weg | Größe relativ zu ATR(15m), per Regler kalibrierbar |
| **M5 Sweep-Detektor** | Sweep eines Rand-Levels, Reaktion innerhalb `N` Kerzen | Docht jenseits des Levels, Schluss zurück innerhalb |
| **M6 Sequenz** | Zustandsautomat für Modell A und Modell B | Schritte werden nacheinander abgehakt, kein Überspringen |
| **M7 Entry-Prüfung** | Entry-Zone, Reaktion bestätigt, Filter, Fenster, Zähler | Midnight Open, 10:00-Fenster, Max-Stop, 2R-Check, Wiederholungsregeln |
| **M8 Management** | Stop, Ziel, 5-Minuten-Uhr, +1R-Test, virtueller Exit | Zeit ab Entry-Kerze, Höchststand seit Entry |
| **M9 Anzeige und Alerts** | Kleine Statustabelle, Linien, Boxen, iPhone-Alerts | `alert()` mit festen Texten |

**Technische Regeln für den Code:**
- Signale nur auf **geschlossenen Kerzen** (`barstate.isconfirmed`).
- HTF-Daten **ohne Lookahead**, damit nichts im Nachhinein verschoben wird.
- Zeitzone fest auf `America/New_York`, Sommerzeit wird automatisch beachtet.
- Anzahl von Linien und Boxen begrenzen und alte FVGs aufräumen (Pine-Limit).
- Alle Zahlen aus `REGELWERK.md` Abschnitt 11 sind **Einstellungen**, keine festen Werte.
- Ein Kalender ist in Pine nicht verfügbar. Der News-Tag wird per **Schalter** gesetzt.

**Alerts für das iPhone** (nur Hinweise, keine Orders):

| Alert | Wann |
|---|---|
| `SETUP` | Rand-Level gesweept und Reaktion da (nur Info) |
| `ENTRY LONG/SHORT` | Reaktion bestätigt, alle Filter ok, mit Stop und Ziel im Text |
| `MOMENTUM-EXIT` | 5 Minuten um, +1R nicht erreicht |
| `ZIEL / STOP` | virtuell erreicht |

*Hinweis:* Alerts brauchen je nach TradingView-Plan ein Bezahl-Abo. Das prüfen wir vorab.

---

## 4. Abnahmetests mit deinen Referenztagen

Bevor der Indikator als fertig gilt, prüfen wir ihn an deinen echten Tagen. Die erwarteten Ergebnisse
unten stammen aus deinen Journalen und sind **Hypothesen**. Du bestätigst sie mit deinen Charts.

| Tag | Erwartung laut Regelwerk v1.2 |
|---|---|
| 09.10. | 8:30-Short gegen bullishen 1H-Bias → **blockiert** (Modus „nur Trend“). Der Indikator zeigt ihn als „blockiert“. |
| 22.10. | Short nach London-High-Sweep um 10:00 bei bearishem Bias → **Signal**. |
| 27.11. | Long nach Asia-Low-Sweep um ca. 10:10 → Signal, **wenn** Preis unter Midnight Open und Bias bullish. |
| 01.12. | Shorts um 09:14–09:46 → **kein Signal** (vor 10:00, 10:00-Daten). |
| 18.11., 20.11. | Entries um 10:12 und 10:28 → prüfen, ob die Sequenz erkannt wird. |

Zählt ein Tag nicht wie erwartet, entscheiden wir gemeinsam: **Regel falsch oder Erwartung falsch?**

---

## 5. Teststrategie

**Varianten (immer nur eine Sache ändern):**

| Test | Vergleich |
|---|---|
| Entry-Modell | nur A / nur B / beide |
| Midnight-Open-Filter | an / aus |
| Pfad-Check (Hindernis) | an / aus |
| Momentum-Test | keiner / +0,5R / +1R |
| Fenster | 10:00–11:00 / 09:30–11:00 |
| Seite | Long / Short getrennt |

**Regeln gegen Selbstbetrug:**
1. Parameter **vorher** festlegen und danach nicht „passend drehen“.
2. Den Zeitraum teilen: Teil 1 zum Entwickeln, Teil 2 nur zum Kontrollieren.
3. Gebühren und Slippage als Parameter ansetzen. Sie bleiben Annahmen.
4. Faustregel: Unter etwa 30 Setups pro Variante sagen die Zahlen fast nichts aus. Dann beobachten, nicht entscheiden.

**Grenzen von TradingView:**
- Die 1-Minuten-Historie ist begrenzt (je nach Plan).
- Der Strategy Tester löst die Reihenfolge von Stop und Ziel innerhalb einer Kerze nur grob auf.
- Der 5-Minuten-Test lässt sich nur so genau prüfen wie die Datentiefe es erlaubt.
- Simulation ist keine Prognose. Es gibt von mir keine erfundenen Trefferquoten.

**Zweite Datenquelle:** deine eigenen Trades in TradeZella (mit Tags aus `JOURNAL.md`).
Sie sind der Gegencheck zum Strategy Tester.

---

## 6. Risiken und Gegenmaßnahmen

| Risiko | Gegenmaßnahme |
|---|---|
| Zu viele Regeln, zu viele Einstellungen | Maximal ein Setup, zwei Entry-Modelle, wenige Schalter |
| „Groß genug“ für ein Gegen-FVG ist Augenmaß | Regler kalibrieren und im Journal prüfen, ob Hindernisse tatsächlich gestoppt haben |
| Indikator zeigt Signal, du zögerst | Journal-Tag „Fear of Loss / Early Exit“, Regel steht vorher fest |
| Repainting | Nur geschlossene Kerzen, kein Lookahead, Abnahmetest mit Bar-Replay |
| Overfitting | Teilung der Daten, Parameter einfrieren, Forward-Test |
| Zu viele Trades am Tag | Harte Obergrenze: 2 Versuche pro Idee, 2 Trades pro Tag, Tag endet nach erstem Gewinner |

---

## 7. Ablauf der nächsten Schritte

1. Du liest `TAGESPLAN.md` und `JOURNAL.md` und sagst, was du ändern willst.
2. Wir legen das Regelwerk endgültig fest (Version 1.x → **eingefroren**).
3. Ich baue den **Indikator** (Pine v6) und ein Dokument mit Einstellungen und Anleitung.
4. Wir prüfen ihn an den Referenztagen (Abschnitt 4).
5. Ich baue die **Strategy-Version** und wir fahren die Varianten (Abschnitt 5).
6. Forward-Test: Mindestens 20 Handelstage mit Journal, ohne Regeländerung.
7. Review: Was funktioniert? Was streichen wir?

## 8. Fertig, wenn …

- Der Indikator markiert deine Referenztage wie erwartet (oder wir haben die Abweichung begründet).
- Kein Signal ändert sich nachträglich (Bar-Replay-Test).
- Alle Alerts kommen auf dem iPhone an.
- Das Journal wird in unter 5 Minuten pro Tag ausgefüllt.
- Du kannst jede Regel erklären, ohne in die Datei zu schauen.
