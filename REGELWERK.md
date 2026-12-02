# Persönliches Regelwerk – ES/NQ, NY-AM-Momentum (Entwurf v1.2)

**Status:** Entwurf zur gemeinsamen Prüfung. Noch nicht getestet. Alle Zahlen in
Abschnitt 11 sind Startwerte (Parameter), keine Ergebnisse. Es gibt hier bewusst
keine Trefferquoten oder Performance-Aussagen.

**Kernidee in einem Satz:**
Ein Rand-Level wird gesweept → der Preis reagiert in Richtung des 1H-Bias → Displacement
→ MSS → ein 1m-FVG wird respektiert → Entry. Das Ziel ist das nächste Hindernis oder das
Ziel-FVG. Läuft der Preis nach 5 Minuten nicht mit +1R, steigst du aus.

---

## 1. Begriffe (feste Sprache)

| Begriff | Definition (programmierbar) |
|---|---|
| **FVG** | 3-Kerzen-Lücke. Bullish: `low[0] > high[2]`, Zone = `[high[2], low[0]]`. Bearish gespiegelt. |
| **Rand-Level** | Außenlinie des Tages: Asia H/L, London H/L, Pre-Market H/L (08:00–09:30 ET), PDH/PDL (ganzer Vortag bis 18:00 ET). |
| **Zone** | Alles Innere: offene FVGs (ab 15m), OB, kleine Hochs/Tiefs. Wird nur als Ziel oder Hindernis genutzt. |
| **Sweep** | Ein Docht handelt jenseits eines Rand-Levels (High: darüber, Low: darunter). |
| **Reaktion (Sweep)** | Die Sweep-Kerze oder eine der nächsten `N` 1m-Kerzen schließt wieder innerhalb des Levels. |
| **Displacement** | 1m-Kerze mit Körper ≥ `k × ATR(14, 1m)` in Richtung, die ein FVG hinterlässt. |
| **MSS** | 1m-Körperschluss über dem letzten 1m-Swing-High (Long) bzw. unter dem Swing-Low (Short) nach dem Sweep. |
| **BOS** | Nur auf **1H**: Körperschluss jenseits des letzten bestätigten 1H-Swings. Darunter heißt es MSS. |
| **Bias** | Richtung des letzten 1H-BOS. Bullish = nur Longs, bearish = nur Shorts. |
| **Offenes FVG** | Weder „erledigt“ noch „verletzt“. |
| **Erledigt (HTF-FVG)** | Der Preis hat reagiert und ist zu einem anderen FVG oder einer Liquidity gelaufen. |
| **Verletzt** | 1m-/15m-Körperschluss jenseits der Fernkante der Zone. *(bestätigt)* |
| **IFVG (inverses FVG)** | Ein FVG, das verletzt wurde, wechselt die Rolle. Ein bearishes FVG, das mit Körperschluss nach oben durchbrochen wird, wird zum bullishen IFVG (Unterstützung). Umgekehrt für Shorts. |
| **Reaktion bestätigt (Entry-FVG)** | Nach Berührung des 1m-FVG schließt eine 1m-Kerze in Handelsrichtung über (Long) bzw. unter (Short) der Zonenmitte, ohne Körperschluss jenseits der Fernkante. |
| **Hindernis** | Großes offenes Gegen-FVG (≥15m) zwischen Entry und Ziel. „Groß“ = Höhe ≥ `h × ATR(14, 15m)`, per Augenmaß kalibrierbar. |
| **R** | Abstand Entry → Stop. |

> Intern/extern aus deinen Juli-Notizen heißt hier **Rand** und **Zone**. Der Indikator zeigt
> am Signal nur das Label „Rand-Sweep“ oder „Zonen-Reaktion“. Es steuert nichts, damit wir
> später mit Daten prüfen können, ob die Unterscheidung etwas bringt.

## 2. Vorbereitung (automatisch, ab 08:00 ET)

**Pflicht:** Asia H/L, London H/L, Pre-Market H/L, PDH/PDL, Midnight Open (00:00 ET).
**Kontext:** offene FVGs ≥15m (Ziel/Hindernis), 4H-FVGs als Fallback-Ziel.
**Gestrichen (v1):** 20-Tage-Mitte, ADR-Regeln, „3 Schlusskurse“, R1/R2/R4-Rezepte, PM-Baum.

## 3. Richtung

1. **Bias** = Richtung des letzten 1H-BOS.
2. **Ziel-FVG** = nächstes offenes FVG (≥15m) in Bias-Richtung. Gibt es keins, nimm das nächste offene **4H-FVG**.
3. Kein Bias oder kein Ziel → **kein Trade**.
4. **Midnight-Open-Filter (hart):** Long nur unter dem Midnight Open, Short nur darüber.
   Gesperrte Signale werden trotzdem angezeigt („blockiert: MO“).

## 4. Setup (ein Setup, zwei Entry-Modelle)

**Long (Bias bullish):**
1. Ein Rand-**Low** (Asia/London/Pre-Market-Low, PDL) wird gesweept. Der Sweep ist höchstens `S` Minuten alt.
2. Reaktion (siehe Begriffe).

Danach gibt es **zwei Entry-Modelle**. Pro Idee zählt nur das, was zuerst vollständig ist:

- **Modell A – FVG-Retest:**
  3. Displacement nach oben.
  4. MSS nach oben.
  5. Das Displacement hinterlässt ein bullishes 1m-FVG nach dem Sweep. Das ist die Entry-Zone.
- **Modell B – IFVG:**
  3. Ein bearishes 1m-FVG, das während der Sweep-Bewegung entstand, wird von einer Displacement-Kerze nach oben **invertiert** (Körperschluss über seiner Oberkante).
  4. Die invertierte Zone ist jetzt das IFVG (Unterstützung). Das ist die Entry-Zone.
  5. Ein zusätzliches MSS wird **nicht** verlangt, die Inversion ist die Bestätigung. *(Annahme, per Schalter änderbar.)*

**Short:** spiegelverkehrt (Bias bearish, Rand-**High**).

Fehlt eine Zutat, gibt es keinen Entry. Es werden keine Zutaten „nachgereicht“.

## 5. Entry

- **Fenster:** 10:00–11:00 ET. Vor 10:00 gibt es keinen Entry.
- **10:00-Daten-Tag (manueller Schalter):** Entry frühestens 10:10.
- **Trigger:** Der Preis läuft zurück in die Entry-Zone (Modell A: 1m-FVG, Modell B: IFVG). Zeigt sich die Reaktion (bestätigt), steigst du am Schlusskurs dieser Kerze ein. Keine Perfektion nötig.
- **Wartezeit:** höchstens `W` Kerzen nach der Berührung. Danach ist die Idee verworfen.
- **Verletzt:** Körperschluss jenseits der Fernkante → Idee verworfen.
- **Zu weit gelaufen:** Hat der Preis schon `>= f %` der Strecke bis zum Ziel zurückgelegt → kein Entry.

## 6. Stop, Ziel, Pfad-Check

- **Stop:** hinter dem Sweep-Extrem plus Puffer. Ist der Stop größer als `MaxStop`, gibt es keinen Trade.
- **Pfad-Check (Schalter, Standard an):**
  - Liegt zwischen Entry und Ziel ein Hindernis, ist das **Ziel die Nahkante des Hindernisses**.
  - Bis dorthin müssen mindestens **2R** drin sein, sonst kein Trade.
  - Steht der Preis schon im Gegen-FVG: kein Trade.
- **Ziel:** das Nähere aus Hindernis-Nahkante, nächster Liquidity und Ziel-FVG. Es muss ≥ 2R entfernt sein.

## 7. Management

| Zeitpunkt | Regel |
|---|---|
| Entry + 5 Minuten | **Momentum-Test:** Hat der Trade `+1R` (Parameter) erreicht, wird gehalten. Sonst **virtueller Exit** („raus“). |
| Bei +1R | Stop auf Break-even (Schalter). |
| Ziel erreicht | Idee beendet. |
| 11:30 ET | Zwangs-Exit offener virtueller Trades. |

## 8. Wiederholung

- Nach einem Momentum-Exit oder Stop: Wenn die **Idee gültig** ist, darfst du erneut rein.
  Gültig heißt: Das Sweep-Extrem ist nicht gebrochen und das Ziel nicht erreicht. Es muss eine **neue Struktur** (neues MSS + neues 1m-FVG) entstanden sein.
- Ziel erreicht → keine Wiederholung dieser Idee.
- **Maximal 2 Versuche pro Idee und 2 Trades pro Tag.**
- **Tag endet** nach dem ersten Gewinner (Schalter, Standard an), nach 2 Trades oder um 11:30.

## 9. No-Trade

- Vor 10:00 ET.
- FOMC/NFP-Tag (manueller Schalter, TradingView liefert keinen Kalender).
- 10:00-Daten vor dem Impuls.
- Kein Bias oder kein Ziel-FVG.
- Midnight-Open-Filter verletzt.
- Entry-Zutat fehlt oder Reaktion nicht bestätigt.
- Hindernis zu nah (< 2R).
- Stop größer als `MaxStop`.

## 10. Indikator-Ausgaben

- Levels, offene FVGs und der Ziel-Pfeil ab 08:00 ET.
- Statusleiste: Bias, Ziel, Sweep erkannt, Sequenz-Schritte (1–5), Filter-Status.
- Entry-Signal mit Stop, Ziel und R. Eine **5-Minuten-Uhr** läuft als virtueller Exit mit.
- iPhone-Alerts: Sweep erkannt (nur Info), **Entry bestätigt**, **Momentum-Exit**, Ziel/Stop.
- Gesperrte Signale und Zähler je Filter. Long und Short werden getrennt gezählt.
- Nur geschlossene Kerzen lösen Signale aus (kein Repainting). HTF-Daten über `request.security`
  ohne Lookahead.

## 11. Parameter (Startwerte, alle einstellbar)

| Parameter | Start | Hinweis |
|---|---|---|
| Asia / London (ET) | 20:00–00:00 / 02:00–05:00 | übliche Session-Zeiten, in den Einstellungen änderbar |
| Pre-Market (ET) | 08:00–09:30 | bestätigt |
| PDH/PDL | ganzer Vortag, Tagesende 18:00 ET | bestätigt, Auslegung bitte gegenprüfen |
| Pivot 1H-Swing | 2 links / 2 rechts | |
| Reaktion `N` | 3 Kerzen | |
| Displacement `k` | 1.5 × ATR(14,1m) | |
| Sweep-Alter `S` | 120 min | |
| Wartezeit `W` | 5 Kerzen | |
| Hindernis `h` | 0.5 × ATR(14,15m) | per Augenmaß kalibrieren |
| `MaxStop` | ES 8 Pkt, NQ 30 Pkt | bestätigt als Startwert |
| Momentum | +1R in 5 min | Varianten 0 / 0.5R / 1R |
| „zu weit“ `f` | 50 % der Strecke zum Ziel | |
| Zwangs-Exit | 11:30 ET | |

## 12. Offene Punkte (brauchen deine Entscheidung)

**Entschieden:**
- **Nur mit dem Trend** (nur Trades in 1H-BOS-Richtung). Umkehr gegen den BOS bleibt ein späterer Test.
- PDH/PDL = ganzer Vortag bis 18:00 ET. Pre-Market = 08:00–09:30 ET. Asia und London gelten als eigene Sessions davor.
- Stop hinter dem Sweep, höchstens 8 Punkte (ES) / 30 Punkte (NQ).
- „Verletzt“ = Körperschluss jenseits der Fernkante.

**Weiterhin offen (keine Eile):**
1. Zonen-Reaktions-Modul (HTF-FVG → HTF-FVG) als spätere Erweiterung, Standard aus.
2. Umkehr-Modus gegen den 1H-Trend als späterer Test.
3. Positionsgröße und Skalierung sind bewusst **nicht** Teil von v1.

## 13. Prüfplan (Strategy-Version)

- Varianten: Entry-Modell A / B / beide, Midnight-Open-Filter an/aus, Pfad-Check an/aus, Momentum 0/0.5R/1R, Fenster 10–11 vs. 09:30–11, Modus A/B, Long vs. Short getrennt.
- **Grenzen:** Die Historie auf 1m ist begrenzt (je nach TradingView-Plan). Der Strategy Tester löst die
  Reihenfolge von Stop und Ziel innerhalb einer Kerze nur grob auf. Gebühren und Slippage werden als
  Parameter angesetzt, bleiben aber Annahmen. Backtest-Ergebnisse sind keine Prognose.
- Deine eigenen TradeZella-Trades sind eine zweite, getrennte Datenquelle. Tags (Entry-Timeframe, Delivery, Fehler) helfen dabei.

## 14. Beobachtungen aus deinen Daten (nicht als Beweis lesen)

- Einträge vor 10:00 waren im Sample klar schlechter als 10:00–11:00.
- Deine größten Gewinner liefen etwa 5–24 Minuten.
- Long und Short unterscheiden sich im Sample, aber der Markt fiel im November stark.
- Heute (01.12.) lagen alle vier Shorts vor 10:00, an einem Tag mit 10:00-Daten.
