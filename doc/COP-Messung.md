# COP-Messung – Stromzähler und Wärmezähler an der SPS

Live-COP und Perioden-COP der Wärmepumpe, berechnet in der SPS (CX5110), angezeigt im TwinCAT-HMI und in Grafana.

- Entscheidungen und Umsetzungsstand: `doc/plans/COP-Messung-Umsetzungsplan.md` (Status-Tabelle)
- Manuals: `doc/Komponenten/Stromzaehler/`, `doc/Komponenten/Waermezaehler/Sharky775/`
- Klemmenbelegung: `doc/Detaillierter-Klemmenplan.md` (Term 18 Kanal 2)

**Stand (2026-12-10):** Konzept und Verdrahtung sind festgelegt.
Der Wärmezähler ist bestellt: gebrauchter **Sharky 775, Art.-Nr. 3057150, Baujahr 2018** (Abschnitt 2.1).
Umgesetzt wird in zwei Phasen:
- **Phase A – Strommessung** (Schritte 3a–3d: SPS, HMI, InfluxDB, Inbetriebnahme) geht zuerst live.
- **Phase B – Wärmezähler und COP** (Schritte 4–8) ist zurückgestellt, bis klar ist, ob sich das Modbus-Modul beschaffen lässt (Entscheidungspunkt E im Plan).

---

## 1. Konzept

| Größe | Quelle | Weg zur SPS | Auflösung / Takt |
|---|---|---|---|
| Elektrische Energie und Leistung (P_el) | Stromzähler B+G E-Tech **DRT428DC-V3** (vorhanden) | S0-Impulsausgang → **EL1008 Term 18 Kanal 2** (EtherCAT) | 2000 Imp./kWh = 0,5 Wh je Impuls |
| Wärmeenergie, Durchfluss, Temperaturen | Wärmezähler **Diehl Sharky 775** (3057150, gebraucht, Bj. 2018, ersetzt PolluCom E) mit Modbus-RTU-Modul | RS485 → Gateway **Waveshare RS485 TO ETH (B)** → Ethernet, Modbus TCP → CX5110 (Lizenz TF6250 vorhanden) | Modul liest den Zähler max. alle 60 s (D-Zelle) bzw. alle 3 min (A-Zelle) |
| Live-Wärmeleistung (P_th) | Durchfluss vom Wärmezähler × ΔT der SPS-Fühler `temperatureFlow` / `temperatureReturn` | intern | jeder SPS-Zyklus |

**Bilanzgrenze:** ganze Anlage. Der DRT428DC zählt Verdichter, Brunnenpumpe, Zwischenkreispumpe und Steuerung.
Der COP ist also ein System-COP inklusive Hilfsenergie.

**Genauigkeit:** ±5 % reichen, keine Eichpflicht.

**Fehler sind rein informativ:** Bei einem Ausfall gibt es einen `LogMessage`-Eintrag, der Status wird rot und der COP zeigt „–“.
Es gibt keinen ERROR-Zustand und keine Abschaltung. `FB_StateMachine` bleibt unberührt.

### Datenfluss

```
 Schaltschrank                                                    Einbauort Wärmezähler (Rücklauf)
 ┌───────────────────────────────────────────────────────┐        ┌──────────────────────────────────┐
 │                                                       │        │  Sharky 775 3057150 (Batterie)   │
 │  DRT428DC-V3 ── S0 (Kl. 20/21) ──► EL1008 Term 18 CH2 │        │   └ Modbus-RTU-Modul             │
 │                                        │ EtherCAT     │        │      Kl. 60/61 ◄── SELV-Netzteil │
 │                                        ▼              │        │                    12–24 V, ≤1 m │
 │                         CX5110  192.168.178.14        │        │       Kl. 90(+)/91(−) RS485      │
 │                           │ Ethernet                  │        └──────────────┬───────────────────┘
 │                           │ Modbus TCP, Port 502      │                       │
 │  Waveshare RS485 TO ETH (B)  192.168.178.15 ◄─────────┼── Switch/Heimnetz     │
 │    Versorgung 24 V (DR-4524)                          │                       │
 │    A / B ◄────────────────────────────────────────────┼─── J-Y(St)Y, 1 Paar ──┘
 └───────────────────────────────────────────────────────┘

 CX5110 ──ADS──► TwinCAT-HMI (http://192.168.178.14:1010/)
        ──ADS──► InfluxDB-Brücke (../HeatpumpInfluxDb, Pi 192.168.178.84) ──► InfluxDB ──► Grafana
```

---

## 2. Stückliste (Schritt 8)

### 2.1 Gekaufter Wärmezähler (bestellt 2026-12-10)

Gebraucht über eBay bei einem gewerblichen Händler, 79,20 € inkl. MwSt.
Bildschirmfoto des Angebots: `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_3057150.png`.

| Typenschild | Wert |
|---|---|
| Typ / Art.-Nr. | SHARKY 775, **3057150** |
| Seriennummer | 6 DME40 6398 4080 |
| Baujahr / Konformität | Made in Germany 2018; CE **M18** 0102 (Metrologie-Jahr 2018, benannte Stelle 0102 = PTB); Baumuster DE-10-MI004-PTB013 |
| Durchfluss | qp 2,5 m³/h, qs 5 m³/h, qi 0,025 m³/h, **DN20**, PS/PN 16 |
| Temperatur | Θq 5…130 °C, Θ 1…180 °C, ΔΘ 3…175 K, **Pt500** |
| Klassen | Genauigkeitsklasse 2, E2/M2, IP54 |
| Anzeige | Energie in **MWh** mit 3 Nachkommastellen (Foto: 207,275 MWh) → Auflösung 1 kWh |

**Warum dieser Zähler:** Zur Wahl stand auch ein Sharky 775 mit Art.-Nr. 3040222 (Baujahr 2013, noch „Hydrometer“-Beschriftung, 99 €).
Der 3057150 ist 5 Jahre jünger, also mit mehr Batterie-Restlaufzeit.
Bei ihm ist das Risiko geringer, dass das Modbus-Modul nicht erkannt wird; eine Mindest-Firmware nennt der Modbus-Userguide nicht.
Außerdem ist er günstiger.
Die Eichfrist (5 Jahre) ist abgelaufen. Das spielt keine Rolle, denn ±5 % reichen und eine Eichpflicht gibt es nicht.
Die Diehl-Artikelnummer steht für eine komplette Konfiguration. Batterietyp und Fühlerbauform lassen sich daraus nicht ablesen.

**Bei Lieferung prüfen:**

| Punkt | Soll | Wenn nicht |
|---|---|---|
| Baulänge / Zählergewinde | **130 mm** zwischen den Dichtflächen, Gewinde **G1B** (≈ 33 mm außen, 11 Gänge/Zoll) | passt nicht (DN20/qp 2,5 gibt es auch mit 190 mm) → Rückgabe |
| Batterie | Typ feststellen (A- oder D-Zelle); kein **E-9** (Batterie fast leer) | A-Zelle: neue D-Zelle einsetzen (laut Handbuch ist die Versorgung im Feld tauschbar) oder Update-Periode 1800 (Abschnitt 4) |
| Einbauort | Schleife 3 zeigt **„Outlet“ bzw. „cold pipe“** (= Rücklauf) | im Fenster „Outlet/Inlet“ Taste > 6 s halten; insgesamt nur 8 Änderungen möglich, laut Handbuch vor dem Befüllen |
| Temperaturfühler | Bis qp 2,5 sitzt ein Fühler im Zählergehäuse, bei Rücklauf-Einbau der Rücklauffühler (blau). Der freie Fühler (rot) kommt in die Fühlerstelle im Vorlauf: Bauform passend (Direktfühler M10×1 für Kugelhahn oder Tauchhülse), Kabellänge ausreichend | Fühler-/Adaptersatz besorgen |
| Steckplätze | Belegung prüfen (Handbuch DE 6.2.1 „Anzeige der Steckplatzbelegung“); das Modbus-Modul braucht einen freien Steckplatz | vorhandenes Modul entfernen |
| Display | **E-7** („kein sinnvolles Ultraschall-Empfangssignal, Luft in der Messstrecke“) ist bei leerem Zähler normal und muss nach Befüllen und Entlüften verschwinden | Entlüften; bleibt E-7 → Defekt |

### 2.2 Einbaumaße – Austausch PolluCom E

Am Messingkörper des alten PolluCom wurde ein Außengewinde von ca. 33 mm gemessen. Das ist **G1** (Nenn-Außendurchmesser 33,25 mm; G¾ = 26,4 mm, G1¼ = 41,9 mm).

| | PolluCom E (alt) | Sharky 775 (neu) |
|---|---|---|
| qp | 2,5 m³/h | 2,5 m³/h |
| Baulänge | 130 mm | 130 mm |
| Zählergewinde | G1B | G1B |
| Verschraubung (Rohranschluss) | R¾ | R¾ |
| Druckverlust bei qp | 205 mbar | 100 mbar |
| Druckverlust bei 1,85 m³/h (umgerechnet) | ≈ 110 mbar | ≈ 55 mbar |

- **Gleiche Maße, also direkter Austausch:** Die vorhandenen Verschraubungen (Überwurfmutter G1, Einschraubteil R¾) weiterverwenden, wenn sie nicht korrodiert sind.
  2 neue Flachdichtungen G1 einsetzen.
- **Vorsicht bei der Größenbezeichnung:** Händler nennen diesen Zähler teils „¾ Zoll“ (nach dem Rohranschluss R¾), teils „1 Zoll“ (nach dem Zählergewinde G1).
  Gemeint ist derselbe Zähler. Ein Zähler mit G¾B (DN15, 110 mm) passt **nicht**.
- qp 2,5 ist die richtige Größe: Bei qp 1,5 lägen die ca. 1,85 m³/h Heizungsdurchfluss über dem Nenndurchfluss.

### 2.3 Noch zu beschaffen

Vor der Bestellung des Netzteils prüfen: Gibt es 230 V am Einbauort?

| Pos | Menge | Komponente | Spezifikation / Hinweis |
|---|---|---|---|
| 1 | 1 | ~~Wärmezähler Diehl Sharky 775~~ | **bestellt** 2026-12-10, siehe 2.1 |
| 2 | 1 | Diehl **Modbus-RTU-Modul** für Sharky 775 | Diehl-Art.-Nr. **3071008** bzw. **3071093**. Beide Nummern sind im Handel, die passende beim Händler bestätigen lassen. Gefunden u. a. bei Comptoir des Pros (FR, 3071008, 156,96 € netto, 3–4 Wochen) und Sofinther/Hellopro (FR, 3071093, Preis auf Anfrage). Das Modul kommt in einen der zwei Steckplätze des Rechenwerks |
| 3 | 1 | SELV-Netzteil für das Modul | 12–24 V AC/DC, ≥ 0,5 W (Modul max. 500 mW), am Einbauort, Leitung zum Modul **≤ 1 m** |
| 4 | 1 | Sicherung 100 mA mit Halter | zwischen Netzteil und Modul (Empfehlung Diehl) |
| 5 | 1 | Gateway **Waveshare RS485 TO ETH (B)** | Hutschiene 35 mm, Versorgung laut Wiki 9–24 V DC, Modus „Modbus TCP<-->RTU“ |
| 6 | n m | Datenleitung **J-Y(St)Y 2×2×0,8** | Länge nach Aufmaß; Paar 1 = RS485 A/B, Paar 2 = Reserve |
| 7 | 2 | Widerstand **120 Ω, ¼ W** | Busabschluss an beiden Enden |
| 8 | 1 | Patchkabel RJ45 | Gateway → Netzwerk-Switch |
| 9 | ca. 2 m | Litze **0,5 mm²** (z. B. H05V-K) + Aderendhülsen 0,5 mm² | S0-Verdrahtung im Schaltschrank (schon für Schritt 3d nötig), + 24-V-Zuleitung Gateway |
| 10 | 2 | Flachdichtung G1 | Zählerverschraubung; alte Dichtung zum Vergleich mitnehmen |
| 11 | (1) | Lithium-Batterie **D-Zelle 3,6 V** für Sharky 775 (Ersatzbatterie mit Stecker) | nur falls eine A-Zelle eingebaut ist oder E-9 erscheint |

### 2.4 Bestellangaben für ein Neugerät (Referenz)

Eine allgemeingültige Bestellnummer gibt es nicht. Diehl verkauft nicht an Endkunden.
Diehl Metering Deutschland (Ansbach, metering-germany-info@diehl.com, Tel. +49 981 1806-0) vermittelt Fachhändler.
Dafür diese Angaben schicken:

```
Diehl SHARKY 775 Ultraschall-Kompaktwärmezähler, MID, Anwendung Wärme
- qp 2,5 m³/h, DN20, Baulänge 130 mm, Zählergewinde G1B, Messing, PN16
- mit Verschraubungen R¾ (oder ohne, wenn die vorhandenen weiter genutzt werden)
- Einbauort Rücklauf, Energieeinheit kWh
- Batterie D-Zelle 3,6 V (bis 16 Jahre)
- Temperaturfühler Pt500, Direktfühler M10×1 für Kugelhahn, Kabellänge 1,9 m (Alternativen 2,9 / 4,9 / 9,9 m)
- ohne integriertes Funkmodul
- dazu 1× Modbus-RTU-Modul (Diehl-Art.-Nr. 3071008 bzw. 3071093)
```

---

## 3. Verdrahtung

### 3.1 Stromzähler DRT428DC → EL1008 (S0, Klemmen 20 und 21)

Die S0-Verdrahtung gehört zu Schritt 3d (Phase A). Sie hängt nicht vom Wärmezähler ab.

#### Welcher Zähler?

Eingebaut ist der **DRT428DC-V3** (Foto `doc/Komponenten/Stromzaehler/B+G_E-Tech_DRT428DC-V3.jpeg`).
Das V3-Datenblatt und die Anleitung zum DRT428DC-MID zeigen dasselbe Anschlussschema:

| Klemme | Funktion | Quelle |
|---|---|---|
| **20** | **S0+** (Kollektor des Optokopplers) | Schema „Beschaltung“ in beiden PDFs: „+“ über Klemme 20 |
| **21** | **S0−** (Emitter des Optokopplers) | Schema „Beschaltung“ in beiden PDFs: „−“ über Klemme 21 |

Die **Impulswerte gelten nur aus dem V3-Datenblatt**: **2000 Imp./kWh, Impulslänge 30 ms**.
Die MID-Anleitung nennt 1000 Imp./kWh und 90 ms. Diese Werte gelten nur für das MID-Gerät und **nicht** für den eingebauten Zähler.

#### Funktionsprinzip

Der S0-Ausgang ist ein **potenzialfreier Optokoppler-Transistor**, also ein „elektronischer Schalter“ zwischen Klemme 20 und 21.
Er braucht eine externe Spannung. Bei jedem Impuls schaltet er für 30 ms durch.

Die **EL1008 hat nur Eingangs-Klemmstellen (1-Leiter-Anschluss)**, keine 24-V- oder 0-V-Klemmstellen.
Der Eingang bezieht sich intern auf die **0-V-Powerkontakte** der Klemmenreihe.
Daraus folgt der Stromkreis:

```
DR-4524 +V ──► +24 V ──► Zähler Kl. 20 (S0+) ──► Optokoppler ──► Zähler Kl. 21 (S0−)
          ──► EL1008 Term 18 Klemmstelle 5 (Eingang 2, ca. 3 mA) ──► 0-V-Powerkontakt ──► DR-4524 −V
```

**Wichtig:** Die +24 V für Klemme 20 müssen aus **demselben Netzteil (MeanWell DR-4524)** kommen, das auch die Powerkontakte der EtherCAT-Klemmen speist.
Sonst schließt sich der Stromkreis nicht.
Am einfachsten nimmt man +24 V an derselben Stelle ab, von der auch die vorhandenen Kontakte an Term 6 und Term 18 Kanal 1 ihre 24 V bekommen (z. B. Reihenklemme oder Potenzialverteilung +24 V).
Eine eigene 0-V-Leitung zum Zähler ist **nicht** nötig.

#### Elektrische Prüfung (passt die Beschaltung?)

| Kriterium | S0-Ausgang DRT428DC-V3 | EL1008 / Anlage | Ergebnis |
|---|---|---|---|
| Spannung | max. 27 V DC | 24 V DC (DR-4524) | ✔ (DR-4524 nicht über 27 V hochdrehen) |
| Strom | max. 20 mA | Eingangsstrom typ. 3 mA | ✔ kein Vorwiderstand nötig |
| Pegel „1“ | Spannungsabfall am durchgeschalteten Transistor ca. 1–2 V | „1“ bei 11–30 V (EN 61131-2 Typ 3) → ca. 22 V am Eingang | ✔ |
| Pegel „0“ | Sperrstrom im µA-Bereich | „0“ bei −3…+5 V | ✔ |
| Impulslänge | 30 ms | Eingangsfilter 3 ms, PlcTask 10 ms → Impuls ist ≥ 2 Zyklen sichtbar | ✔ |
| Impulsfrequenz | 2000 Imp./kWh | bei 3,3 kW: 1,8 Imp./s (Abstand ≈ 550 ms). Sicher erfasst bis ca. 40 kW | ✔ |
| Leitungslänge | max. 20 m | ca. 1 m (mittlere → obere Hutschiene) | ✔ |
| Querschnitt | S0-Klemmen max. 0,8 mm² | 0,5 mm² mit Aderendhülse | ✔ |

#### Anschlussplan

```
   MeanWell DR-4524                 DRT428DC-V3 (mittlere Hutschiene)        EL1008 Term 18 (obere Hutschiene)
  ┌──────────────┐                 ┌────────────────────────────┐          ┌──────────────────────────────┐
  │              │   Ader S0-1     │                            │          │  LED  1 ● ● 2                │
  │  +V  ●───────┼──(24-V-Vert.)───┼──► Kl. 20  (S0+)           │          │                              │
  │              │                 │        │                   │          │  Klemmstelle 1  = Eingang 1  │ ← vorhanden (Durchfluss ZK)
  │              │                 │      ⟋ Optokoppler         │          │  Klemmstelle 5  = Eingang 2  │ ← NEU
  │              │                 │        │                   │ Ader S0-2│                              │
  │              │                 │     Kl. 21  (S0−) ●────────┼──────────┼──► Klemmstelle 5             │
  │              │                 └────────────────────────────┘          │                              │
  │  −V  ●───────┼──────────── 0 V über Einspeisung/Powerkontakte ─────────►│  0-V-Powerkontakt (intern)   │
  └──────────────┘                                                         └──────────────────────────────┘
```

#### Verbindungsliste

| Nr. | Von | Nach | Leiter | Bemerkung |
|---|---|---|---|---|
| S0-1 | +24-V-Verteilung (DR-4524, gleicher Abgriff wie die übrigen DI-Kontakte) | DRT428DC **Kl. 20 (S0+)** | 0,5 mm², Aderendhülse, Farbe wie vorhandene +24-V-Verdrahtung | Polung beachten |
| S0-2 | DRT428DC **Kl. 21 (S0−)** | EL1008 **Term 18, Klemmstelle 5 (Eingang 2)** | 0,5 mm², Aderendhülse, Signalader beschriften „S0 Stromz.“ | – |

#### Lage von Term 18 und Klemmstelle 5

Die Reihenfolge der Klemmen steht in `HeatpumpSPS.tsproj` (Scan-Reihenfolge = Lage auf der Hutschiene). Von links, direkt rechts vom CX5110:

```
CX5110 │EL3152│EL2004│EL3204│EL3102│EL1008│EL1008│EL3204│EL2622│EL2622│EL3204│EL9011
       │Term 2│Term 3│Term 4│Term 5│Term 6│Term18│Term 7│Term 9│Term 8│Term19│Endklemme
         1.     2.     3.     4.     5.     6.     7.     8.     9.     10.
```

- **Term 18 ist die 6. Klemme, die rechte der beiden EL1008.** Die Nummer „Term 18“ ist nur ein Name; die Klemme wurde später zwischen Term 6 und Term 7 eingefügt.
- Erkennungsmerkmal: An Term 18 steckt bisher nur **eine** Ader (Klemmstelle 1, Durchflusswächter Zwischenkreis). Term 6 links daneben ist voll belegt.
- Passive Klemmen (z. B. eine Potenzialeinspeisung) stehen nicht in der Konfiguration und würden die Zählung verschieben. Das Erkennungsmerkmal gilt trotzdem.

```
      Term 18 (EL1008), Vorderseite
     ┌───────────────────────┐
     │   Run ●               │
     │    1 ●     ● 2   ◄────┼── LED Eingang 2 (blinkt mit dem S0-Impuls)
     │    3 ●     ● 4        │
     │    5 ●     ● 6        │
     │    7 ●     ● 8        │
     ├───────────┬───────────┤
     │   [ 1 ]   │   [ 5 ]   │ ◄── Klemmstelle 5 = Eingang 2 → Ader S0-2 (von Zähler Kl. 21)
     │ Eingang 1 │ Eingang 2 │     (links: vorhandene Ader Durchflusswächter ZK)
     ├───────────┼───────────┤
     │   [ 2 ]   │   [ 6 ]   │
     │ Eingang 3 │ Eingang 4 │
     ├───────────┼───────────┤
     │   [ 3 ]   │   [ 7 ]   │
     │ Eingang 5 │ Eingang 6 │
     ├───────────┼───────────┤
     │   [ 4 ]   │   [ 8 ]   │
     │ Eingang 7 │ Eingang 8 │
     └───────────┴───────────┘
```

Die EL1008-Belegung laut Beckhoff: Klemmstellen 1–4 = Eingänge 1, 3, 5, 7 (linke Reihe), Klemmstellen 5–8 = Eingänge 2, 4, 6, 8 (rechte Reihe).
**Eingang 2 = Klemmstelle 5, rechte Reihe oben.** Vor dem Anschließen mit dem Aufdruck der Klemme abgleichen.
Die Klemmstellen sind Federklemmen: mit einem kleinen Schlitzschraubendreher den Federkontakt in der eckigen Öffnung aufdrücken, Ader in die runde Öffnung stecken, Schraubendreher herausziehen, Zugprobe.

#### Arbeitsschritte

> Arbeiten am Zähler nur durch eine Elektrofachkraft (Vorgabe des Herstellers).
> Die S0-Klemmen liegen am Zähler neben den 400-V-Klemmen.

1. **Anlage spannungsfrei schalten.** Der Zähler kann **vor** dem Hauptschalter der WP liegen.
   Dann die Vorsicherung im Hausverteiler abschalten und gegen Wiedereinschalten sichern.
   Spannungsfreiheit an den Zählerklemmen L1–L3 IN feststellen.
2. Klemmenabdeckung des Zählers öffnen. Klemmen 20/21 suchen (kleine Schraubklemmen, am Gerät beschriftet).
3. **Ader S0-1:** von der +24-V-Verteilung zu Kl. 20. **Ader S0-2:** von Kl. 21 zu Term 18 Klemmstelle 5.
   Die Leitungsführung im Kabelkanal von der mittleren zur oberen Hutschiene ist zulässig, wenn die Ader für die höchste Spannung im Kanal isoliert ist (H05V-K: 300/500 V).
   Wenn möglich, nicht parallel zu Schütz- oder Motorleitungen führen.
4. Klemmen anziehen, Zugprobe, Abdeckung schließen, Adern beschriften.
5. Spannung einschalten, dann prüfen (nächster Abschnitt).

#### Prüfung nach dem Verdrahten

| Prüfung | Erwartet | Wenn nicht |
|---|---|---|
| Last einschalten (z. B. WP läuft oder Zwischenkreispumpe von Hand) | **LED Kanal 2 an Term 18 blinkt synchron mit der S0-LED am Zähler** (2× je Wh; bei 2,5 kW ca. 1,4×/s) | LED nie an → Kl. 20/21 vertauscht oder 24 V fehlt (Spannung Kl. 20 gegen 0 V messen: 24 V) |
| Standby | seltene Impulse (bei ca. 15 W ein Impuls alle 2 min) | – |
| LED dauernd an | darf nicht vorkommen | Eingang direkt an +24 V (Optokoppler überbrückt) oder Ader S0-1/S0-2 verwechselt |
| XAE online (vor Schritt 3a möglich) | I/O-Baum: Term 18 → Channel 2 → Input wechselt TRUE/FALSE | – |

Nach Schritt 3a: `pd.sensor.s0PulseElectricMeter` mit Term 18 Channel 2 verknüpfen, dann den Zählerstand abgleichen (Abschnitt 5.3).

### 3.2 Wärmezähler Sharky 775 – Modbus-RTU-Modul

Das Modul steckt in einem der zwei Modulsteckplätze im Rechenwerk des Sharky und ist über das Flachbandkabel verbunden.
Die Kabel führt man durch die Kabelschutztüllen unten in das Gehäuse.

| Modulklemme | Funktion | Anschluss |
|---|---|---|
| **60** | Versorgung (polaritätsunabhängig) | SELV-Netzteil 12–24 V AC/DC, über Sicherung 100 mA |
| **61** | Versorgung (polaritätsunabhängig) | SELV-Netzteil |
| **90 (+)** | RS485 nicht invertierend | Gateway **A** |
| **91 (−)** | RS485 invertierend | Gateway **B** |

**Versorgung (Diehl-Vorgaben):**

- Nur ein **SELV**-Netzteil, **eins pro Modul**, Leitung **≤ 1 m** (z. B. 2×0,75 mm²).
- 100-mA-Sicherung zwischen Netzteil und Modul.
- **Nie** Versorgung an 90/91 anschließen.
- Das Modul ist galvanisch getrennt (Versorgung und RS485).
- Der Zähler selbst läuft weiter auf seiner Batterie. Laut Handbuch darf er bei **D-Zelle höchstens jede Minute**, bei **A-Zelle höchstens alle 3 Minuten** ausgelesen werden.
  Wird öfter gelesen, kommt Fehler E-5. Die Update-Periode des Moduls entsprechend einstellen (Abschnitt 4).

**Erstinbetriebnahme bei offenem Gehäuse** (Diehl, Kap. 5.4):

1. Versorgung ein → Status-LED blinkt einmal.
2. Taster drücken → LED leuchtet, solange der Taster gedrückt ist.
3. Register lesen (Abschnitt 5.1) → LED blinkt bei Kommunikation.

### 3.3 RS485-Leitung Modul ↔ Gateway

```
 Sharky-Modbus-Modul                                                  Waveshare RS485 TO ETH (B)
  Kl. 90 (+) ●──┬──────────── Paar 1, Ader a (z. B. rot) ──────────────┬──● A (485+)
                │                                                      │
              [120 Ω]               J-Y(St)Y 2×2×0,8                  [120 Ω]
                │                                                      │
  Kl. 91 (−) ●──┴──────────── Paar 1, Ader b (z. B. schwarz) ──────────┴──● B (485−)

  Schirm/Beidraht: an beiden Enden NICHT auflegen (Diehl-Vorgabe), isolieren.
  Paar 2: Reserve.
```

- **Verdrilltes Paar** verwenden (beide Adern aus *einem* Paar). Diehl empfiehlt 120 Ω Wellenwiderstand (z. B. Belden 9841).
  J-Y(St)Y reicht bei 9600 Baud und Hausinstallationslänge.
- **Abschluss 120 Ω an beiden Enden**, direkt an den Klemmen (am Modul mit der Ader in Kl. 90/91, am Gateway an A/B).
  Laut Diehl genügt der Standardabschluss in störarmer Hausumgebung. Fail-Safe-Biasing ist optional.
  Das Wiki sagt nicht, ob das Waveshare-Gerät einen zuschaltbaren Abschluss hat.
  Hat es einen, ihn **statt** des externen Widerstands nutzen, nicht beides.
- **Polarität:** Diehl 90 (+) → Waveshare A, Diehl 91 (−) → Waveshare B. Bei Modbus-Timeouts trotz korrekter Parameter zuerst A/B tauschen.
- Keine GND-Ader nötig. Die RS485-Seite des Moduls ist galvanisch getrennt.
- Im Schaltschrank **getrennt von 230/400-V-Leitungen** führen. J-Y(St)Y ist eine Fernmeldeleitung.

### 3.4 Gateway Waveshare RS485 TO ETH (B)

| Anschluss | Verbindung |
|---|---|
| Versorgung +/− (Schraubklemme) | **DR-4524 +V / −V** (0,5 mm²) |
| RS485 A / B | Leitung vom Sharky-Modul + 120 Ω (Abschnitt 3.3) |
| RJ45 | Patchkabel zum Netzwerk-Switch, an dem auch der CX5110 hängt |

- **Montage:** Hutschiene 35 mm an einem freien Platz im Schaltschrank. Die obere Schiene mit dem CX5110 ist voll.
- **Versorgungsspannung:** Das Waveshare-Wiki nennt **9–24 V DC**. Der DR-4524 liefert nominal 24 V, also genau die Obergrenze.
  Vor dem Anschließen das Typenschild bzw. die Anleitung des gelieferten Geräts prüfen und die Ausgangsspannung des DR-4524 messen.
- Die Signalseite des Gateways ist nicht isoliert. Das ist hier unkritisch, weil das Sharky-Modul isoliert ist.

---

## 4. Modbus-Registertabelle (Sharky-775-Modbus-Modul)

Quelle: `SHARKY_775_Modbus_RTU_Modul_Userguide_EN.pdf` (12/2023), Kap. 6.2–6.6.

- Funktionscodes 0x03 (Holding) und 0x04 (Input). Die Messwerte liegen in **beiden** Registerarten.
- **Big-Endian:** höherwertiges Wort zuerst, kein Word-Swap. Beispiel aus dem Userguide: `0x4640 0xE400` = 12345,0.
- „Adresse“ = Modbus-Adresse (0-basiert, so in `FB_MBReadInputRegs`).
  „Register“ = 1-basierte Schreibweise (30001 + Adresse bzw. 40001 + Adresse).

### Messwerte (Float, IEEE 754, je 2 Register)

| Größe | Adresse | Register | Einheit prüfen: Unit-Code-Adresse → erwarteter Code | SPS-Ziel (Schritt 4) |
|---|---|---|---|---|
| Wärmeenergie | **8** | 30009 | 7 → **4 (MWh)** beim Zähler 3057150 (3 = kWh) | `pd.energy.energyThermalTotal` |
| Volumen | 18 | 30019 | 17 → 20 (m³) | – (Diagnose) |
| Leistung | **28** | 30029 | 27 → **34 (kW)** | `pd.energy.meterPower` |
| Durchfluss | **38** | 30039 | 37 → **27 (m³/h)** | `pd.energy.flowRate` |
| Vorlauftemperatur | **46** | 30047 | 45 → 41 (°C) | `pd.energy.meterTempFlow` |
| Rücklauftemperatur | **54** | 30055 | 53 → 41 (°C) | `pd.energy.meterTempReturn` |
| Temperaturdifferenz | 62 | 30063 | 61 | – (Diagnose) |
| **Fehlercode** | **164** | 30165 | Hex, 1 Register | `pd.energy.meterErrorCode` |

Die SPS liest pro Abfrage **Adresse 0, 64 Register** (deckt alle Messwerte ab) und **Adresse 164, 1 Register**.

Diehl weist darauf hin: Die Floats rechnet das Modul aus den Festkomma-Werten (Int32 + Koeffizient, z. B. Energie an Adresse 0/2) und sie können leicht vom Display abweichen.
Für ±5 % sind die Floats ausreichend.
Bei der Inbetriebnahme die **Einheiten-Codes** prüfen. Der gekaufte Zähler 3057150 zeigt die Energie in **MWh** an.
Die SPS muss deshalb nach dem Einheiten-Code umrechnen (4 = MWh → × 1000 auf kWh). Andere Zähler können auch kWh oder GJ liefern.
Den Koeffizienten (Adresse 2) ebenfalls prüfen, er ist die Auflösung der Energie (siehe Abschnitt 6, Genauigkeit).

### Fehlercodes (Adresse 164)

| Code | Bedeutung | Zähleranzeige |
|---|---|---|
| 0x0000 | kein Fehler | – |
| 0x0100 | keine Kommunikation Modul ↔ Zähler | – |
| 0x0008 | Parameterspeicher beschädigt | C-1 |
| 0x0004 | keine Netzversorgung (nur mit Netzmodul) | E-8 |
| 0x0028 | Durchfluss-Messfehler, Wandler | E-4 |
| 0x0050 | Temperatur außerhalb −9,9…190 °C (Fühler kurzgeschlossen/unterbrochen) | E-1 |
| 0x0070 | Durchfluss-Messfehler, Luft im Messrohr | E-7 |
| 0x0084 | Batterie leer | E-9 |
| 0x00B0 | negative Temperaturdifferenz / Fühler vertauscht | E-3 |
| 0x00D0 | falsche Durchflussrichtung | E-6 |
| 0x00F0 | Leckage | – |
| 0x0010 | Datenpuffer-Überlauf (Update-Periode zu kurz) | E-5 |

### Konfigurationsregister (Holding)

| Adresse | Register | Inhalt | Default | Soll |
|---|---|---|---|---|
| 1000 | 41001 | Slave-ID `0xHHLL`: HH = 1 automatisch aus Seriennummer, HH = 0 statisch; LL = ID 1–247 | 0x0101 | **0x0001** (statisch, ID 1) |
| 1001 | 41002 | Update-Periode in 0,1 s | 600 (= 60 s) | **600** bei D-Zelle, **1800** bei A-Zelle (nicht kleiner) |
| 1002 | 41003 | Baudrate (UInt32, 2 Register) | 9600 | 9600 |
| 1005 | 41006 | Parität (ASCII: 'N' = 78, 'E' = 69, 'O' = 79) | 'N' | 'N' |
| 1006 | 41007 | Stoppbits | 1 | 1 |

---

## 5. Konfiguration

### 5.1 Sharky-Modbus-Modul

Werkseinstellung: 9600 Baud, 8N1. Die Slave-ID wird **automatisch aus den letzten drei Stellen der Seriennummer** gebildet
(Userguide Kap. 6.1.1, z. B. …026 → 26, …351 → 51, …300 → 247).
Die Seriennummer bzw. Sekundäradresse steht auf dem Gehäuse oder im Info-Menü des Zählers (Anzeige „SEC_Adr“).

Die Slave-ID fest auf 1 setzen. Das geht vom Linux-PC über das Gateway, sobald dieses konfiguriert ist (Abschnitt 5.2).
`mbpoll` gibt es als Debian/Ubuntu-Paket. Bei `modpoll` sind die Optionen gleich, nur heißt `-B` dort `-f`. Beide zählen Register ab 1.

```bash
# aktuelle (automatische) ID ermitteln, z. B. 26 – Test: Energie lesen
mbpoll -m tcp -a 26 -r 9 -c 1 -t 3:float -B -1 192.168.178.15

# Slave-ID statisch auf 1 setzen (Holding-Adresse 1000 = Register 1001, Wert 0x0001)
mbpoll -m tcp -a 26 -r 1001 -t 4 192.168.178.15 1

# nur bei A-Zelle: Update-Periode auf 180 s (Holding-Adresse 1001 = Register 1002, Wert 1800)
mbpoll -m tcp -a 1 -r 1002 -t 4 192.168.178.15 1800

# Kontrolle mit neuer ID: Slave-ID (0x0001) und Update-Periode (600 bzw. 1800)
mbpoll -m tcp -a 1 -r 1001 -c 2 -t 4 -1 192.168.178.15
```

Nach einem Werksreset des Moduls (Taster ≥ 15 s) ist die automatische ID wieder aktiv. Dann diesen Schritt wiederholen.

### 5.2 Gateway Waveshare RS485 TO ETH (B)

Werkseinstellung laut Waveshare-Wiki: IP **192.168.1.200** (nach einem Werksreset 192.168.1.254), Weboberfläche ohne Passwort.
Konfiguration im Browser (PC vorübergehend auf 192.168.1.x) oder mit dem Waveshare-Tool Vircom (Windows).
Werksreset: nach dem Einschalten den Pin „NC“ 5 s brücken.

| Einstellung | Wert |
|---|---|
| IP-Modus | statisch |
| IP-Adresse | **192.168.178.15** (vorher prüfen: frei und außerhalb des DHCP-Bereichs des Routers) |
| Subnetzmaske / Gateway | 255.255.255.0 / 192.168.178.1 |
| Seriell | **9600 Baud, 8 Datenbits, keine Parität, 1 Stoppbit** |
| Umsetzung (Protokoll) | **„Modbus TCP<-->RTU“** → das Gerät stellt den TCP-Port automatisch auf **502** |
| Speicher-Modus (Storage-type gateway) | **ausschalten**, wenn die Oberfläche das anbietet (siehe unten) |

**Speicher-Modus:** Ab Werk arbeitet das Gateway als „Storage-type gateway“.
Es fragt gelernte Anfragen selbstständig zyklisch ab und beantwortet TCP-Anfragen aus seinem Puffer.
Fällt dann das Modul aus, liefert das Gateway eventuell weiter alte Werte, und die SPS erkennt den Ausfall nicht über einen Timeout.
Deshalb auf Durchleitung (Non-storage) umstellen.
Lässt sich das nicht abschalten, siehe Hinweis für Schritt 4 im Umsetzungsplan.

### 5.3 SPS-Parameter (`GVL.configValues`)

| Parameter | Typ | Default | Ab Schritt | Bedeutung |
|---|---|---|---|---|
| `s0PulsesPerKWh` | UINT | 2000 | 3a (Phase A) | Impulskonstante DRT428DC-V3; nicht im HMI, Änderung nur über XAE |
| `electricMeterSetReading` | LREAL | 0 | 3a (Phase A) | Zählerstand-Abgleich: Wert > 0 eintragen (Display-Wert in kWh), die SPS setzt den Offset so, dass `energyElectricTotal` = Eingabe, und stellt den Parameter wieder auf 0. LREAL, weil REAL bei Zählerständen über 100 000 kWh zu ungenau wird |
| `heatMeterIp` | STRING(15) | '192.168.178.15' | 4 (Phase B) | IP des Gateways |
| `heatMeterUnitId` | BYTE | 1 | 4 (Phase B) | Modbus-Slave-ID des Moduls |
| `heatMeterPollSec` | UINT | 10 | 4 (Phase B) | Abfrageintervall der SPS (das Modul aktualisiert trotzdem nur alle 60 s) |
| `heatMeterTimeoutSec` | UINT | 180 | 4 (Phase B) | ohne gültige Antwort so lange → `meterOk := FALSE` |
| `copSettlingSec` | UINT | 300 | 5 (Phase B) | Live-COP erst gültig, wenn der Verdichter so lange läuft |

Die Datentypen der Phase-B-Parameter legen die Schritte 4 und 5 endgültig fest.

**Zählerstand abgleichen:** Display ablesen (z. B. 6171,73 kWh am 2026-12-09) und im HMI unter Settings als `electricMeterSetReading` eintragen.
Am besten bei geringer Last, damit zwischen Ablesen und Eingabe kaum Impulse anfallen.

---

## 6. Berechnung (Schritte 3a und 5)

### SPS-Strukturen

- `pd.energy : ST_Energy`, schrittweise erweitert:
  - 3a (Phase A): `powerElectric` (REAL kW), `energyElectricTotal` (LREAL kWh)
  - 4 (Phase B): `energyThermalTotal` (LREAL kWh, vom Wärmezähler), `flowRate` (m³/h), `meterTempFlow`, `meterTempReturn`, `meterPower`, `meterOk`, `meterErrorCode`, `meterLastUpdate`
  - 5 (Phase B): `powerThermal`, `copLive`, `copLiveValid`, `copLastCycle`, `copToday`, `copMonth`, `copYear`, `calibrationFactor`
- Persistente Daten in zwei getrennten Strukturen (`VAR_GLOBAL PERSISTENT` in `GVL`). Eine spätere Erweiterung der COP-Struktur soll den Stromzählerstand nicht gefährden.
  - 3a: `GVL.electricMeterPersistent : ST_ElectricMeterPersistent`: S0-Impulszähler `pulseCount` (ULINT), `offsetKWh` (LREAL)
  - 5: `GVL.copPersistent : ST_CopPersistent`: Periodenstartwerte el./th. für Zyklus/Tag/Monat/Jahr, letzte Tag-/Monat-/Jahr-Kennung, Kalibrierfaktor (Init 1,0)
- FBs in `POUs/energy/`, zusammengefasst in `FB_Energy`:
  - 3a: `FB_ElectricMeter`, `FB_Energy`; MAIN: `fbEnergy(pd := pd);` nach `fbProcessdata`
  - 4: `FB_HeatMeterModbus`
  - 5: `FB_CopCalculator`
  - Die Schritte 4 und 5 ergänzen nur Aufrufe in `FB_Energy`, MAIN bleibt unverändert.

### Elektrische Energie und Leistung

Umgesetzt in `POUs/energy/FB_ElectricMeter.TcPOU` (Schritt 3a):

```
energyElectricTotal [kWh] = offsetKWh + pulseCount / s0PulsesPerKWh
P_el [kW]                 = (N / s0PulsesPerKWh) × 3600 / T [s]
                            Messfenster von Impuls zu Impuls, T ≥ 30 s, N = Impulse im Fenster (ohne Startimpuls)
P_el                      = 3600 / (s0PulsesPerKWh × t [s]),  sobald das < P_Fenster / 2 ist   (t = Zeit seit dem letzten Impuls)
P_el                      = 0, wenn > 60 s kein Impuls
```

- Das Fenster beginnt und endet an einem Impuls. Deshalb gibt es keinen Zählfehler von ±1 Impuls; die Unschärfe ist nur der SPS-Zyklus (10 ms auf ≥ 30 s).
  P_el wird alle ≈ 30 s neu berechnet. Nach dem Verdichterstart dauert es also bis zu ≈ 60 s, bis P_el den Betriebswert zeigt.
- **Abfall ohne Impulse:** Seit dem letzten Impuls ist höchstens die Energie eines Impulses geflossen. Bleibt der nächste Impuls länger als den doppelten mittleren Abstand aus (z. B. Verdichter aus), zeigt die SPS diese Obergrenze.
  P_el fällt dadurch sofort ab: von 2,5 kW auf < 0,9 kW nach 2 s und < 0,2 kW nach 10 s.
  Erst ab dem doppelten Abstand, damit normale Schwankungen des Impulsabstands P_el nicht verfälschen.
- Wegen des 60-s-Timeouts zeigt die SPS Leistungen **unter 30 W als 0** an (Standby). Die Energie zählt trotzdem jeden Impuls.

### Live-Wärmeleistung und Live-COP

```
P_th [kW] = k × 1,15 × flowRate [m³/h] × (temperatureFlow − temperatureReturn) [K]
copLive   = P_th / P_el
```

- 1,15 kWh/(m³·K) = ρ·c_p/3600 von Wasser bei ca. 40 °C (992 kg/m³ × 4,18 kJ/(kg·K)).
- `flowRate` kommt vom Wärmezähler (Aktualisierung alle 60 s bei D-Zelle, alle 3 min bei A-Zelle). Der Durchfluss ist bei fester Pumpendrehzahl nahezu konstant.
  ΔT kommt von den SPS-Fühlern (Term 4 Kanal 3/4) in jedem Zyklus.
- **Gültig** (`copLiveValid`) nur, wenn alle drei Bedingungen erfüllt sind:
  - Verdichter läuft seit ≥ `copSettlingSec`
  - `meterOk`
  - P_el > 0,3 kW
- Plausibilität: 1,85 m³/h × 5 K × 1,15 ≈ 10,6 kW; bei 2,5 kW P_el ergibt das COP ≈ 4,3.
  Der Erwartungsbereich ist P_th 9,6–12 kW, P_el 2,1–3,3 kW, COP 3,3–5,4.

### Zyklus-COP und Selbstkalibrierung

- **Zyklus:** beginnt mit der steigenden Flanke `pd.actor.operatingStateCompressor`.
  Er endet, wenn Verdichter **und** `operatingStateWaterPump` aus sind (inkl. Cooldown).
- `copLastCycle = ΔE_th(Wärmezähler) / ΔE_el(S0)`
- **Kalibrierfaktor k** am Zyklusende, nur wenn ΔE_th ≥ 5 kWh:
  ```
  k_neu = ΔE_th(Wärmezähler) / ∫ P_th,unkorrigiert dt
  k_neu begrenzt auf 0,8 … 1,2
  k     = k + 0,3 × (k_neu − k)          (EMA, α = 0,3; persistent)
  ```
  k gleicht Offsets zwischen SPS-Fühlern und Wärmezähler aus.

### Perioden-COP

- `copToday`, `copMonth`, `copYear` (Kalenderjahr = JAZ) = ΔE_th / ΔE_el seit Periodenbeginn, inklusive Standby-Verbrauch.
- Periodenwechsel über `GVL.fbLocalTime.systemTime`, nur bei `bValid`. Die Startwerte sind persistent.
- Bei ΔE_el < 0,1 kWh gibt es keinen Wert.

### Genauigkeit

- **S0:** 0,5 Wh je Impuls, Zähler Klasse 1. Vernachlässigbar.
- **Wärmeenergie:** Die Auflösung des Energieregisters steht im Koeffizienten (Adresse 2). Der Zähler 3057150 zeigt MWh mit 3 Nachkommastellen, also **1 kWh Auflösung**.
  Damit ist der Zyklus-COP kurzer Zyklen grob (±1 kWh auf 10–20 kWh).
  Deshalb gilt die 5-kWh-Schwelle für die Kalibrierung. Tages-, Monats- und Jahres-COP sind davon kaum betroffen.

### Fehlerbehandlung

| Fall | Reaktion |
|---|---|
| `heatMeterTimeoutSec` (180 s) ohne gültige Modbus-Antwort | `meterOk := FALSE`, `LogMessage(WARNING, …)`, COP „–“ |
| Fehlercode ≠ 0x0000 | `meterOk := FALSE`, Code in `meterErrorCode`, `LogMessage` |
| Wiederkehr | `meterOk := TRUE`, `LogMessage(INFO, …)` |
| kein S0-Impuls | P_el = 0 nach 60 s, Live-COP ungültig (P_el ≤ 0,3 kW) |
| alle Fälle | Zustandsmaschine unbeeinflusst, keine Abschaltung |

---

## 7. Inbetriebnahme-Checkliste

Punkte 1–4 und 17a gehören zu **Phase A** (Schritt 3d), die übrigen zu **Phase B**.

| # | Prüfung | Erwartet |
|---|---|---|
| 1 | S0-Verdrahtung (Abschnitt 3.1, Prüfung) | LED Term 18 Kanal 2 blinkt synchron zur S0-LED des Zählers |
| 2 | XAE: Build fehlerfrei, `pd.sensor.s0PulseElectricMeter` ↔ Term 18 Channel 2 verknüpft, aktiviert | – |
| 3 | Zählerstand abgleichen (`electricMeterSetReading`), nach 24 h vergleichen | SPS-Zählerstand = Display (≤ 0,01 kWh Abweichung) |
| 4 | P_el im RUNNING | 2–3,3 kW, vergleichbar mit der kW-Anzeige des DRT428DC |
| 5 | Wärmezähler bei Lieferung prüfen (Abschnitt 2.1) | 130 mm / G1B, Batterietyp bekannt, kein E-9, Einbauort Rücklauf, Fühler passend, Steckplatz frei |
| 6 | Wärmezähler eingebaut, befüllt, entlüftet | kein E-7, Durchfluss im Display ≈ 1,85 m³/h im RUNNING |
| 7 | Modul-Erstinbetriebnahme (Abschnitt 3.2) | LED-Reaktionen wie beschrieben |
| 8 | Gateway konfiguriert (Abschnitt 5.2), `ping 192.168.178.15` | Antwort |
| 9 | Slave-ID statisch 1, Update-Periode (Abschnitt 5.1) | Register 1001 = 0x0001, 1002 = 600 (D-Zelle) bzw. 1800 (A-Zelle) |
| 10 | Messwerte vom PC lesen: `mbpoll -m tcp -a 1 -r 1 -c 32 -t 3:float -B -1 192.168.178.15` (bzw. `modpoll … -f`) | Werte an Register 9, 29, 39, 47, 55 = Sharky-Display (Energie, Leistung, Durchfluss, T-VL, T-RL) |
| 11 | Einheiten-Codes (Register 8, 28, 38) und Fehlercode (Register 165) | 4 (MWh) beim Zähler 3057150, 34 (kW), 27 (m³/h); Fehlercode 0 |
| 12 | SPS-Werte `pd.energy.*` vs. Sharky-Display | Energie (in kWh umgerechnet), Durchfluss, Temperaturen stimmen |
| 13 | Live-P_th vs. Register „Leistung“ | gleiche Größenordnung; k wandert nach einigen Zyklen gegen den Endwert |
| 14 | COP im RUNNING | 3,3–5,4 |
| 15 | Fehlerfall: Gateway abziehen | nach 180 s `meterOk` FALSE, Log-Eintrag, COP „–“, Zustandsmaschine läuft normal weiter |
| 16 | Tageswechsel | `copToday` beginnt neu |
| 17a | HMI-Strom-Kachel und Grafana (Phase A) | P_el und Zählerstand sichtbar; `LeistungElektrisch`/`EnergieElektrisch` in InfluxDB |
| 17b | HMI-COP-Kachel und Grafana (Phase B) | zeigen die COP-Werte |

---

## 8. Quellen

- `doc/Komponenten/Stromzaehler/B+G_E-Tech_DRT428DC-V3_Datenblatt.pdf`: S0 2000 Imp./kWh, 30 ms, max. 27 V DC / 20 mA, Kl. 20/21, Polung im Schema
- `doc/Komponenten/Stromzaehler/B+G_E-Tech_DRT428DC-MID_Anleitung.pdf`: gleiches Anschlussschema, max. Kabellänge 20 m
- `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_Modbus_RTU_Modul_Userguide_EN.pdf`: Klemmen 60/61, 90/91, Abschluss, Register, Fehlercodes
- `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_Installation_and_User_Guide_EN.pdf`: Messraten (D-Zelle: Durchfluss 1 s, Temperatur 4 s)
- `doc/Komponenten/Waermezaehler/Sharky775/Ultraschall Energiezaehler SHARKY 775 - Betriebsanleitung.pdf` (DE, SW F04-004, 10/2019): Versorgung A-/D-Zelle/Netzteil im Feld tauschbar, Auslesehäufigkeit (A-Zelle alle 3 min, D-Zelle jede Minute), Vorlauf/Rücklauf-Einstellung (Schleife 3, max. 8 Änderungen), Fühler im Durchflusssensor bis qp 2,5, Fehlercodes (E-7, E-9)
- `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_3057150.png`: Typenschild des gekauften Zählers (eBay-Angebot)
- Diehl-Datenblatt SHARKY 775 (DE, 11/2020, Kopie bei ead-heizkostenabrechnung.de): qp 2,5 / DN20 / 130 mm, G1B, Verschraubung R¾, Δp 100 mbar, Fühlerkabel Pt500 1,9 / 2,9 / 4,9 / 9,9 m
- `doc/Komponenten/Waermezaehler/PolluCom_E-S_Technisches_Datenblatt.pdf`: PolluCom qp 2,5 = 130 mm, G1B, Δp 205 mbar
- Modbus-Modul-Artikelnummern: Comptoir des Pros (3071008), Sofinther und Hellopro (3071093)
- Beckhoff EL1008 (beckhoff.com/EL1008, Infosys-Anschlussbelegung): 1-Leiter, Typ 1/3, „1“ 11–30 V, 3 mA, Filter 3 ms, Klemmstelle 5 = Eingang 2
- Waveshare-Wiki „RS485 TO ETH (B)“: 9–24 V DC, Hutschiene, Default-IP 192.168.1.200, Modus „Modbus TCP<-->RTU“ (Port 502), Speicher-Modus
