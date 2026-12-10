# UMSETZUNGSPLAN – COP-Messung online in SPS, HMI und InfluxDB

Branches (in jedem betroffenen Repo: `HeatpumpSPS`, `../HeatpumpHMI`, `../HeatpumpInfluxDb`):
- **Phase A (Strommessung):** `feature/cop-messung`. Abweichend vom Plan sind `HeatpumpSPS` und `../HeatpumpHMI` schon am 2026-12-10 vor der Inbetriebnahme nach `master` gemergt und die Branches gelöscht (Auftrag Nutzer); weitere Phase-A-Arbeiten dort direkt auf `master`.
  `../HeatpumpInfluxDb`: Schritt 3c auf `feature/cop-messung`, Merge nach `master`, sobald `LeistungElektrisch` in InfluxDB ankommt
- **Phase B (COP):** `feature/cop-waermezaehler`, neu von `master`, erst nach Entscheidungspunkt E

Erstellt: 2026-12-09 (Grilling-Session). Geändert: 2026-12-10 (Strommessung vorgezogen, Grilling Q18–Q31; Zählerstand-Abgleich wieder entfernt, SPS/HMI nach `master` gemergt, 3c umgesetzt)

## Status

| Phase | Schritt | Inhalt | Repo | Voraussetzung | Status |
|---|---|---|---|---|---|
| – | 1 | Manuals herunterladen | SPS | – | ☑ erledigt 2026-12-09 |
| – | 2 | Dokumentation (Konzept, Klemmenplan, CLAUDE.md) | SPS | – | ☑ erledigt 2026-12-09 |
| A | 3a | SPS: S0-Strommessung + `FB_Energy` + MAIN-Aufruf | SPS | – | ☑ erledigt 2026-12-10, Build unter Windows verifiziert, vom Nutzer verknüpft, aktiviert und online geprüft 2026-12-10 |
| A | 3b | HMI: Strom-Kachel (nur P_el) | HMI | 3a | ☑ erledigt 2026-12-10, Zählerstand und Settings-Abgleich wieder entfernt 2026-12-10 (Prüfung im Designer + Veröffentlichen durch Nutzer offen) |
| A | 3c | InfluxDB: P_el | InfluxDb | 3a | ☑ Code erledigt 2026-12-10 (Bauen auf dem Pi + Neustart durch Nutzer offen) |
| A | 3d | Inbetriebnahme Strom (Nutzer) + Merge nach `master` | alle | 3a–3c | ◐ SPS und HMI gemergt 2026-12-10; Inbetriebnahme und Merge InfluxDb offen |
| – | E | Entscheidungspunkt: Modbus-Modul beschaffbar? | – | – | ☐ offen |
| B | 4 | SPS: Wärmezähler per Modbus TCP | SPS | 3d, E = ja | ⏸ zurückgestellt |
| B | 5 | SPS: COP-Rechnung + Perioden | SPS | 4 | ⏸ zurückgestellt |
| B | 6 | HMI: COP-Kachel + Settings | HMI | 5 | ⏸ zurückgestellt |
| B | 7 | InfluxDB: Wärme-/COP-Felder | InfluxDb | 5 | ⏸ zurückgestellt |
| B | 8 | Hardware Wärmezähler + Inbetriebnahme (Nutzer) | – | E = ja | ◐ Wärmezähler bestellt 2026-12-10 (Sharky 775 3057150, gebraucht); Rest ⏸ |

Die S0-Verdrahtung des Stromzählers ist aus Schritt 8 in Schritt 3d gewandert.

## Arbeitsregeln für jede Umsetzungs-Session

1. Diese Datei vollständig lesen; nur den beauftragten Schritt umsetzen.
2. Phase A im betroffenen Repo auf `feature/cop-messung` (anlegen von `master`, falls nicht vorhanden).
   Phase B auf `feature/cop-waermezaehler` (anlegen von `master` nach dem Merge aus 3d). Ein Schritt aus Phase B beginnt erst, wenn E = ja in der Status-Tabelle steht.
3. Vorhandene Muster wiederverwenden (siehe „Fakten“); TcPOU/TcDUT-XML-Aufbau, GUIDs und `Heatpump.plcproj`-Einträge an bestehenden Dateien orientieren.
4. TwinCAT kann unter Linux nicht kompiliert werden → am Ende auflisten, was der Nutzer in XAE bauen/verknüpfen/prüfen muss.
   Unter Windows (TcXaeShell 3.1.4024.62 installiert) baut Claude das SPS-Projekt selbst über das Automation Interface (siehe Umsetzungsnotizen „Verifikation 3a“).
5. Am Ende: Status-Tabelle aktualisieren (☑ + Datum), unter „Umsetzungsnotizen“ Abweichungen/Erkenntnisse ergänzen, lokal committen „COP Schritt N: …“ (kein Push), Ergebnis kurz berichten.

## Kontext

Bisher wird der COP manuell aus abgelesenen Strom- und Wärmezählerständen berechnet (gelöschte `doc/COP-Berechnung.xlsx`, abrufbar mit `git show c18fe0f^:doc/COP-Berechnung.xlsx`; COP 3,3–5,4). Neu werden beide Zähler an die SPS (CX5110) angebunden; Live-COP und Perioden-COP erscheinen im TwinCAT-HMI und über die ADS→InfluxDB-Brücke in Grafana. Der alte Wärmezähler (Metrona PolluCom E/S, ~2009, mechanisch) wird ersetzt.

**Umplanung 2026-12-10:** Der Wärmezähler ist noch nicht geliefert, und offen ist, ob sich das Diehl-Modbus-Modul beschaffen lässt.
Die Strommessung hängt davon nicht ab. Sie geht deshalb zuerst vollständig live (Phase A: SPS, HMI, InfluxDB/Grafana) und kommt nach `master`.
Wärmezähler und COP (Phase B) folgen erst nach dem Entscheidungspunkt E.

## Entscheidungen (Grilling 2026-12-09)

| # | Thema | Entscheidung |
|-------|-------|-------------|
| Q1 | Anzeige | Live-COP (RUNNING) **und** Perioden-COP; ±5 % genügt, keine Eichpflicht |
| Q2/Q6b | Bilanzgrenze | Ganze Anlage – DRT428DC erfasst Verdichter, Brunnen- und Zwischenkreispumpe, Steuerung |
| Q3 | Budget | Zukauf ok, wenn klar besser |
| Q4/Q10 | Wärmezähler | Ersetzen durch **Diehl Sharky 775** (Ultraschall) |
| Q5 | Protokoll WMZ | **Modbus RTU** (Modul im Sharky) → **RS485↔Modbus-TCP-Gateway** → CX5110 mit vorhandener Lizenz **TF6250** (`Tc2_ModbusSrv`); keine neue Klemme/Lizenz |
| Q6 | Stromzähler | DRT428DC-V3 bleibt, **S0 (2000 Imp/kWh, 30 ms) → EL1008 Term 18 CH2** |
| Q7/Q16 | Einbau | Gleicher Ort wie PolluCom, **qp 2,5 m³/h, 130 mm, G1B, Rücklauf** |
| Q17 (2026-12-10) | Beschaffung WMZ | **Gebrauchter Sharky 775, Art.-Nr. 3057150, Bj. 2018**, eBay (gewerblich), 79,20 €; Energie in **MWh**. Batterietyp (A/D) bei Lieferung prüfen: A-Zelle → neue D-Zelle einsetzen oder Update-Periode 1800 (180 s). Modbus-Modul separat (Diehl 3071008/3071093) |
| Q9 | Versorgung WMZ | **D-Zelle** (16 J.) → Modul liest max. alle **60 s**; Live-P_th rechnet die SPS selbst. Modbus-Modul braucht eigenes SELV-Netzteil 12–24 V (Kabel ≤ 1 m) am Einbauort |
| Q11 | Gateway | **Waveshare „RS485 TO ETH (B)“**, 24 V aus DR-4524, feste IP im Heimnetz (Vorschlag 192.168.178.15) |
| Q8 | TUF-2000M | Nicht Teil des Vorhabens (läuft via ESP32 → HA). Hinweis: `doc/TUF-2000M-Messbereich.png` kam mit Commit 5cc5f0b ins Repo |
| Q12 | Rechnung | Live-COP mit Selbstkalibrierung; Perioden aus Zählerständen (letzter Zyklus, heute, Monat, Kalenderjahr = JAZ); nur Periodenstartwerte persistent |
| Q13 | HMI | Dashboard-Kachel + Settings-Erweiterung; **keine** Historientabellen (Historie in Grafana) |
| Q14 | Export | Bestehende Brücke `../HeatpumpInfluxDb` erweitern |
| Q15 | Fehler | Rein informativ: LogMessage + Status rot + COP „–“, kein ERROR-Zustand, keine Abschaltung |

Verworfen: M-Bus (EtherCAT-Master ED6781 erst ~Q2/2027; KL6781 bräuchte BK1120), EL6021 + TF6255 (Klemme + Lizenz, Hutschiene voll), Impuls-WMZ (1 kWh/Imp zu grob für Live-COP), Netzbetrieb WMZ (Nutzer wählt D-Zelle).

### Entscheidungen 2026-12-10 – Strommessung zuerst

| # | Thema | Entscheidung |
|---|---|---|
| Q18 | Umfang Phase A | Strommessung live = **SPS + HMI + InfluxDB/Grafana** |
| Q19 | Strukturen | Phase A legt nur die Strom-Felder an. Wärmezähler-/COP-Felder und deren Config-Parameter ergänzen die Schritte 4/5 |
| Q20 | Persistenz | Getrennt: `GVL.electricMeterPersistent : ST_ElectricMeterPersistent` (Impulszähler; der Offset ist seit 2026-12-10 entfernt) in 3a. COP bekommt in Schritt 5 eine eigene Struktur `GVL.copPersistent : ST_CopPersistent` (ersetzt das ursprünglich geplante `energyPersistent`). Grund: Eine Strukturänderung kann beim Download die persistenten Werte der geänderten Struktur verwerfen, dann wären Impulszähler und Offset weg |
| Q21 | Perioden | Phase A liefert nur P_el (Zählerstand seit 2026-12-10 entfernt). Tages- und Monatsverbrauch kann Grafana aus `LeistungElektrisch` integrieren (Flux `integral(unit: 1h)` auf kW → kWh). SPS-Perioden (el. und th.) entstehen einmalig in Schritt 5 |
| Q22 | FB_Energy | Schon in 3a, vorerst nur mit `FB_ElectricMeter`. MAIN: `fbEnergy(pd := pd);` nach `fbProcessdata`. Spätere Schritte ergänzen nur Aufrufe in `FB_Energy` |
| Q23 | Branch | Nach verifizierter Phase A Merge `feature/cop-messung` → `master` in allen 3 Repos (SPS und HMI vorzeitig gemergt 2026-12-10, siehe oben). Phase B auf neuem Branch `feature/cop-waermezaehler` von `master` |
| Q24 | Ohne Modbus-Modul | Nur Entscheidungspunkt E. Bei „nein“ neue Grilling-Session zu Alternativen; jetzt keine Ersatzplanung |
| Q25 | Home Assistant | P_el in HA (z. B. ADS-Sensor fürs Energie-Dashboard) ist nicht Teil des Plans; später ohne SPS-Änderung möglich |
| Q26 | Gliederung | Phase A = 3a–3d, dann Entscheidungspunkt E, Phase B = 4–8. Die Nummern bleiben wegen der Querverweise in `doc/COP-Messung.md` |
| Q27 | HMI-Kachel | Dashboard unten links (x ≈ 10–690, y ≈ 485–580): „Leistung el.“ `{0\|.2f} kW`, „Stromzähler“ `{0\|.1f} kWh` (2026-12-10 wieder entfernt), Stil wie die vorhandenen Textblöcke. Rechts daneben bleibt Platz für die COP-Kachel |
| Q28 | HMI-Settings | (2026-12-10 wieder entfernt) Nur `electricMeterSetReading` (**LREAL**, kWh, 2 Nachkommastellen, min 0, TwoWay), linke Spalte ab y ≈ 506, Abschnitt „Stromzähler“. `s0PulsesPerKWh` kommt nicht ins HMI (Gerätekonstante, Änderung nur über XAE) |
| Q29 | InfluxDB | `LeistungElektrisch` (float) und `EnergieElektrisch` (neuer Typ `double`). Flux-Beispiel Tages-/Monatsverbrauch in `doc/Grfana-queries.txt` |
| Q30 | Doku | Plan, `doc/COP-Messung.md`, `CLAUDE.md` sofort angepasst, committet und gepusht |
| Q31 | HMI-Bugfix | Fehlendes `\|BindingMode=TwoWay` bei `pressureLowMin` in `Settings.content` gleich mit behoben (siehe Umsetzungsnotizen) |

## Fakten

- Zykluszeit PlcTask 10 ms (`HeatpumpSPS.tsproj:28`; `Heatpump/PlcTask.TcTTO` sagt 1 ms → am Target prüfen). EL1008-Filter 3 ms → 30-ms-S0-Impuls sicher erfasst.
- Lizenzen CX5110: TC1200, TF2000, TF2015, **TF6250 Modbus-TCP**, TF6701 MQTT (`License-Files/docs/Doc_00976901_8012834_20260421T085630.pdf`). Nicht vorhanden: TF6255, TF6340, TF6420.
- Freie I/Os: Term 18 EL1008 CH2–8, Term 5 EL3102 CH2, Term 19 EL3204 CH3–4, EL2004 CH4, Term 8 EL2622 CH2.
- DRT428DC-V3: 3×230/400 V, 20(80) A, S0 2000 Imp/kWh, Impulsdauer 30 ms, kein Bus. Zählerstand 6171,73 kWh am 2026-12-09.
- Sharky 775 Messraten: D-Zelle Durchfluss 1 s / Temperatur 4 s; Auslesen über Modul max. 1×/min (sonst Fehler E-5); Netzbetrieb unbegrenzt.
  A-Zelle: Temperatur 16 s, Auslesen max. alle 3 min. Die Versorgung (A-/D-Zelle, Netzteil 24 V AC / 230 V AC) ist laut Handbuch im Feld tauschbar.
- Gekaufter Zähler (Typenschild, `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_3057150.png`): SHARKY 775, Art.-Nr. 3057150, SN 6 DME40 6398 4080,
  Bj. 2018 (CE M18 0102), qp 2,5 / qs 5 / qi 0,025 m³/h, DN20, PN16, Pt500, Klasse 2, Anzeige MWh mit 3 Nachkommastellen (1 kWh Auflösung).
- Einbaumaße: Am PolluCom gemessen ≈ 33 mm Außengewinde = G1. PolluCom qp 2,5 und Sharky qp 2,5/DN20 haben beide 130 mm, G1B, Verschraubung R¾.
  Das ist ein direkter Austausch: vorhandene Verschraubungen weiter nutzen, 2 neue Flachdichtungen G1.
- Sharky-775-Modbus-Modul (Diehl Userguide 12/2023): 12–24 V AC/DC, max. 500 mW, Netzteil ≤ 1 m, 100-mA-Sicherung empfohlen; RS485 Klemmen 90/91; 9600 8N1 default; FC 0x03/0x04; Big-Endian (MSB first, kein Word-Swap).
  Float-Register (Modbus-Adresse, je 2 Reg., Input oder Holding): Energie 8, Volumen 18, Leistung 28, Durchfluss 38, T-Vorlauf 46, T-Rücklauf 54, ΔT 62. Fehlercode Adr. 164 (0x0000 = OK, z. B. 0x0028 = E-4).
  Konfiguration (Holding): 1000 Slave-ID (Default 0x0101 = automatisch aus Seriennummer → auf 0x0001 statisch setzen), 1001 Update-Periode in 0,1 s (Default 600 = 60 s; bei D-Zelle nicht kleiner), 1002 Baudrate, 1005 Parität.
- Heizungsdurchfluss ≈ 1,85 m³/h (abgeleitet), P_th 9,6–12 kW, P_el 2,1–3,3 kW (Screenshots `doc/Screenshots_2026_mit_Zwischenkreis/`, alte Excel).
- Bestehende SPS-Muster:
  - `GVL.configValues` (`VAR_GLOBAL PERSISTENT`, `Heatpump/GVLs/GVL.TcGVL`, GVL mit `{attribute 'qualified_only'}`)
  - `GVL.fbLocalTime` (FB_LocalSystemTime, in `POUs/MAIN.TcPOU` aufgerufen; `bValid`, `systemTime`)
  - `LogMessage(E_LogType.INFO|WARNING|ERROR, s1, s2)` (`POUs/utils/LogMessage.TcPOU`)
  - Raw-IO `AT %I*` in `DUTs/ST_Sensor.TcDUT`; Aktoren `pd.actor.operatingStateCompressor` / `operatingStateWaterPump`
  - MAIN: `GVL.fbLocalTime(...); fbProcessdata(pd := pd); fbStateMachine(pd := pd);`
  - HA-Eingabe-Muster: `GVL.waterLevelFromHA` + Watchdog in `FB_Processdata.TcPOU:37-47`
  - Bibliotheken bisher: Tc2_Math, Tc2_Standard, Tc2_System, Tc2_Utilities, Tc3_Module (`Heatpump.plcproj:176-240`)
- HMI (`../HeatpumpHMI`):
  - `Contents/Dashboard.content`: Inhaltsfläche 1268×589 px, Hintergrund `Images/Dashboard7.svg` (TcHmiImage bei 10/20, 1203×558), absolut positionierte TcHmiTextblocks (Wert: 80×26 px, Schrift 20, weiß, zindex 1; Label: 18 px), z. B. Zeile 177 `%f%FormatString('{0|.1f} °C',%s%PLC1.MAIN.pd.sensor.temperatureFlow%/s%)%/f%`.
    Freie Fläche: unten links x ≈ 10–690, y ≈ 485–580 (rechts unten liegt `Textblock_infotext` bei 704/511). Im Designer gegen das SVG prüfen.
  - `Contents/Settings.content`: Label (TcHmiTextblock, left 21, w 300, rechtsbündig) + Eingabe (left ≈ 340, z. B. TcHmiNumericInput 56×26) + Einheit (left 404); Bindung `%s%PLC1.GVL.configValues.x|BindingMode=TwoWay%/s%`. Linke Spalte frei ab y ≈ 506.
- InfluxDB-Brücke (`../HeatpumpInfluxDb/heatpump.cpp`):
  - `initVars()` mit `PdVariable{isTag, name, spsPath, type, floatValue, boolValue, stringValue}`, Pfade ohne `PLC1.` (z. B. `MAIN.pd.sensor.waterLevel`).
  - `readVariables()` kennt nur `"float"` (`AdsVariable<float>`) und `"bool"`. Ein unbekannter Typ schreibt trotzdem das Komma → kaputtes Line-Protocol. LREAL braucht einen eigenen Zweig `"double"` mit `AdsVariable<double>` und höherer Stream-Präzision (Default 6 Stellen).
  - Liest alle 5 s, Measurement `WP`, Bucket `heatpump`; systemd-Service `heatpump` auf Pi 192.168.178.84 (README; nach neuem Build `sudo systemctl restart heatpump`).

## Phase A – Strommessung live

### Schritt 3a – SPS: S0-Strommessung + FB_Energy + MAIN

- `DUTs/ST_Sensor.TcDUT`: `s0PulseElectricMeter AT %I* : BOOL;`
- Neu `DUTs/ST_Energy.TcDUT`, als `energy : ST_Energy` in `ST_ProcessData`. In Phase A nur:
  - `powerElectric : REAL` (kW)
  - ~~`energyElectricTotal : LREAL` (kWh)~~ (2026-12-10 entfernt)
- Neu `DUTs/ST_ElectricMeterPersistent.TcDUT`, im bestehenden `VAR_GLOBAL PERSISTENT`-Block von `GVL` als `electricMeterPersistent : ST_ElectricMeterPersistent;`:
  - `pulseCount : ULINT` (S0-Impulse seit Inbetriebnahme)
  - ~~`offsetKWh : LREAL`~~ (2026-12-10 entfernt)
- `DUTs/ST_ConfigValues.TcDUT` ergänzen (mit Defaults und Kommentar wie die vorhandenen Einträge):
  - `s0PulsesPerKWh : UINT := 2000;`
  - ~~`electricMeterSetReading : LREAL := 0;`~~ (2026-12-10 entfernt) → Wert > 0: Offset so setzen, dass `energyElectricTotal` = Eingabe, `LogMessage(INFO, …)`, danach wieder 0
- Neu `POUs/energy/FB_ElectricMeter.TcPOU`:
  - R_TRIG auf `pd.sensor.s0PulseElectricMeter`, `pulseCount` hochzählen
  - ~~`energyElectricTotal = offsetKWh + pulseCount / s0PulsesPerKWh`~~ (2026-12-10 entfernt)
  - P_el aus dem Impulsabstand, gleitend über ≈ 30 s; P_el → 0, wenn > 60 s kein Impuls
  - Schutz gegen `s0PulsesPerKWh = 0` (keine Division, Wert unverändert lassen)
- Neu `POUs/energy/FB_Energy.TcPOU`: ruft vorerst nur `FB_ElectricMeter` (`pd` als VAR_IN_OUT wie bei `FB_Processdata`).
- `POUs/MAIN.TcPOU`: `fbEnergy(pd := pd);` nach `fbProcessdata(pd := pd);`, vor `fbStateMachine`. Keine Rückwirkung auf `FB_StateMachine`.
- Alle neuen Dateien und den Ordner `POUs\energy` in `Heatpump.plcproj` eintragen (neue GUIDs).

**Fertig wenn:** Code steht. Nutzer-Aktion: in XAE bauen, `s0PulseElectricMeter` mit Term 18 Channel 2 verknüpfen, aktivieren.

### Schritt 3b – HMI (`../HeatpumpHMI`, Branch `feature/cop-messung` existiert schon)

- `Contents/Dashboard.content`: Strom-Kachel unten links (Q27):
  - Label „Leistung el.“ + Wert `%f%FormatString('{0|.2f} kW',%s%PLC1.MAIN.pd.energy.powerElectric%/s%)%/f%`
  - ~~Label „Stromzähler“ + Wert `energyElectricTotal`~~ (2026-12-10 entfernt)
  - Stil, Größen und Tooltips wie die vorhandenen Textblöcke. Rechts daneben Platz für die COP-Kachel aus Schritt 6 lassen.
- ~~`Contents/Settings.content`: Abschnitt „Stromzähler“~~ (2026-12-10 entfernt): linke Spalte ab y ≈ 506 mit `electricMeterSetReading` (TcHmiNumericInput, 2 Nachkommastellen, min 0, Einheit kWh, TwoWay; Tooltip: „Zählerstand vom Display eintragen, die SPS gleicht ab und setzt das Feld auf 0“).

**Fertig wenn:** Nutzer hat das HMI in XAE veröffentlicht und unter http://192.168.178.14:1010/ geprüft.

### Schritt 3c – InfluxDB-Brücke (`../HeatpumpInfluxDb`, Branch `feature/cop-messung`)

- `initVars()`: `LeistungElektrisch` → `MAIN.pd.energy.powerElectric` (`"float"`, REAL in kW). Der vorhandene Typ `"float"` reicht, `readVariables()` bleibt unverändert.
  `EnergieElektrisch` entfällt: `energyElectricTotal` wurde am 2026-12-10 entfernt (siehe Umsetzungsnotizen „Zählerstand-Abgleich entfernt“).

**Fertig wenn:** Nutzer hat auf dem Pi gebaut (`ninja -C build`), `sudo systemctl restart heatpump`, `LeistungElektrisch` in `journalctl -u heatpump -f` sichtbar.

### Schritt 3d – Inbetriebnahme Strom (Nutzer) + Merge

- Nutzer:
  1. S0-Verdrahtung nach `doc/COP-Messung.md` 3.1 (durch eine Elektrofachkraft), Prüfung dort (LED Term 18 Kanal 2).
  2. XAE: bauen, verknüpfen, aktivieren (aus 3a).
  3. HMI veröffentlichen (3b), Brücke auf dem Pi deployen (3c).
  4. `pulseCount` mit dem Display-Zählerstand über 24 h vergleichen (Checkliste `doc/COP-Messung.md` 7, Punkte 1–4).
- Danach Claude auf Auftrag: `feature/cop-messung` in `../HeatpumpInfluxDb` nach `master` mergen (SPS und HMI sind schon gemergt); Push nur, wenn ausdrücklich beauftragt. Status-Tabelle pflegen.

**Fertig wenn:** Verifikation Phase A erfüllt und gemergt.

## Entscheidungspunkt E – Modbus-Modul beschaffbar?

Kriterium: Das Diehl-Modbus-RTU-Modul für den Sharky 775 (3071008 bzw. 3071093) ist zu vertretbarem Preis und mit vertretbarer Lieferzeit bestellbar.

- **Ja:** E = ja (mit Datum) in die Status-Tabelle eintragen. Phase B beginnt auf `feature/cop-waermezaehler` (von `master`).
- **Nein:** neue Grilling-Session zu Alternativen. Die Schritte 4–8 werden dann neu geplant.

## Phase B – COP (zurückgestellt bis E = ja)

### Schritt 4 – SPS: Wärmezähler per Modbus TCP

- `ST_Energy` um die Wärmezähler-Felder ergänzen: `energyThermalTotal` (LREAL kWh), `flowRate` (m³/h), `meterTempFlow`, `meterTempReturn`, `meterPower`, `meterOk`, `meterErrorCode`, `meterLastUpdate`.
- `ST_ConfigValues` ergänzen (mit Defaults): `heatMeterIp` STRING(15) ('192.168.178.15'), `heatMeterUnitId` (1), `heatMeterPollSec` (10), `heatMeterTimeoutSec` (180).
- Bibliothek `Tc2_ModbusSrv` in `Heatpump.plcproj` referenzieren. Nutzer-Aktion: prüfen, ob TF6250-Runtime (CE-Paket) auf dem CX installiert ist.
- Neu `POUs/energy/FB_HeatMeterModbus.TcPOU`: alle `heatMeterPollSec` `FB_MBReadInputRegs` (Adr. 0, 64 Reg.) und Adr. 164 (1 Reg.) an `heatMeterIp:502`, Unit-ID `heatMeterUnitId`; Big-Endian-Floats dekodieren; Einheiten-Codes auswerten (Zähler 3057150 liefert Energie in MWh → × 1000); Werte in `pd.energy`; `meterOk := FALSE` nach `heatMeterTimeoutSec` ohne gültige Antwort oder bei Fehlercode ≠ 0; Flanken → `LogMessage` bei Ausfall/Wiederkehr.
- Aufruf in `FB_Energy`.

**Fertig wenn:** Code; Test erst mit Hardware (Schritt 8).

### Schritt 5 – SPS: COP-Rechnung + Perioden

- `ST_Energy` um `powerThermal`, `copLive`, `copLiveValid`, `copLastCycle`, `copToday`, `copMonth`, `copYear`, `calibrationFactor` ergänzen; `ST_ConfigValues` um `copSettlingSec` (300).
- Neu `DUTs/ST_CopPersistent.TcDUT` + in `GVL` (`VAR_GLOBAL PERSISTENT`) `copPersistent : ST_CopPersistent;`: Periodenstartwerte el./th. für Zyklus/Tag/Monat/Jahr, letzte Tag-/Monat-/Jahr-Kennung, Kalibrierfaktor (Init 1.0).
  `electricMeterPersistent` bleibt unverändert (Q20).
- Neu `POUs/energy/FB_CopCalculator.TcPOU`:
  - Live: `P_th = k × 1,15 × flowRate × (pd.sensor.temperatureFlow − pd.sensor.temperatureReturn)` [kW]; `copLive = P_th / P_el`; gültig nur wenn Verdichter seit ≥ `copSettlingSec` an, `meterOk`, P_el > 0,3 kW.
  - Zyklus: Start = steigende Flanke `pd.actor.operatingStateCompressor`; Ende = Verdichter und `operatingStateWaterPump` aus. `copLastCycle = ΔE_th(WMZ) / ΔE_el`.
  - Selbstkalibrierung am Zyklusende: `k_neu = ΔE_th(WMZ) / ∫P_th_unkorrigiert dt`, nur wenn ΔE_th ≥ 5 kWh; begrenzt 0,8–1,2; EMA α = 0,3; persistent.
  - Perioden: Tag/Monat/Jahr-Wechsel über `GVL.fbLocalTime.systemTime` (nur bei `bValid`); Startwerte persistent; ΔE_el aus `GVL.electricMeterPersistent.pulseCount / s0PulsesPerKWh`; COP = ΔE_th / ΔE_el (inkl. Standby); bei ΔE_el < 0,1 kWh kein Wert.
- Aufruf in `FB_Energy`; MAIN bleibt unverändert. Keine Rückwirkung auf `FB_StateMachine`.

**Fertig wenn:** Code; Nutzer-Aktion: in XAE bauen, Online-Werte prüfen.

### Schritt 6 – HMI: COP-Kachel + Settings (`../HeatpumpHMI`)

- `Contents/Dashboard.content`: COP-Kachel rechts neben der Strom-Kachel aus 3b, mit P_th (kW, 1 Nachkommastelle), Live-COP (2 Nachkommastellen, „–“ wenn `copLiveValid` FALSE), COP Zyklus/heute/Monat/Jahr; Status-Ellipse grün/rot an `pd.energy.meterOk`.
- `Contents/Settings.content`: `heatMeterIp`, `copSettlingSec` (TwoWay).

**Fertig wenn:** Nutzer hat HMI in XAE veröffentlicht und unter http://192.168.178.14:1010/ geprüft.

### Schritt 7 – InfluxDB-Brücke: Wärme-/COP-Felder (`../HeatpumpInfluxDb`)

- Typ `"double"` neu einführen (in 3c nicht mehr nötig, weil `EnergieElektrisch` entfallen ist): `PdVariable` um `double doubleValue`, `readVariables()` um `AdsVariable<double>`; Ausgabe mit ausreichender Präzision (z. B. `std::fixed` + `std::setprecision(3)`), sonst schneiden 6 signifikante Stellen den Zählerstand ab.
- `initVars()` Felder: `LeistungThermisch`, `COP` (0 wenn ungültig), `COP_gueltig` (bool), `EnergieWaerme` (double), `Durchfluss`, `WMZ_Vorlauf`, `WMZ_Ruecklauf`, `WMZ_ok` (bool), `Kalibrierfaktor`.
- `HeatpumpSPS/doc/Grfana-queries.txt`: Flux-Beispiele Tages-/Monats-COP aus Zählerdifferenzen.

**Fertig wenn:** Nutzer hat auf dem Pi gebaut (`ninja -C build`), Service neu gestartet, neue Felder in `journalctl -u heatpump -f` sichtbar.

### Schritt 8 – Hardware Wärmezähler & Inbetriebnahme (Nutzer)

Vor Bestellung prüfen: Sharky-Fühler (Pt500, direkt eintauchend, M10×1) passt in vorhandenen Kugelhahn; 230 V am Einbauort für Modul-Netzteil.
Stückliste: Sharky 775 qp 2,5 / 130 mm / G1B / Rücklauf / Pt500 (✔ bestellt 2026-12-10: 3057150, gebraucht; Batterietyp bei Lieferung prüfen) + Modbus-RTU-Modul (Diehl 3071008/3071093); 2 Flachdichtungen G1; ggf. D-Zelle; SELV-Netzteil 12–24 V am Einbauort (≤ 1 m) + 100-mA-Sicherung; Waveshare RS485 TO ETH (B); verdrilltes Kabel (z. B. J-Y(St)Y 2×2×0,8); 2× 120 Ω.
Konfiguration: Modul Slave-ID statisch 1 (Holding 1000 = 0x0001), Update-Periode 600 (D-Zelle) bzw. 1800 (A-Zelle); Gateway feste IP 192.168.178.15, Modus Modbus TCP↔RTU, 9600 8N1. Danach Verifikation Phase B.
Die Lieferprüfung des Wärmezählers (`doc/COP-Messung.md` 2.1) geht auch schon vor E.

## Verifikation

### Phase A – Strommessung

1. Manuals: jede PDF lesbar, Modell im Text bestätigt (Schritt 1, erledigt).
2. Build in XAE fehlerfrei (Nutzer); vorher XML/GUIDs/plcproj gegen bestehende Dateien geprüft.
3. S0: über 24 h Δ`pulseCount` / 2000 vs. ΔDRT428DC-Display (≤ 0,01 kWh Abweichung); P_el im RUNNING 2–3,3 kW.
4. HMI-Strom-Kachel zeigt P_el.
5. InfluxDB/Grafana: `LeistungElektrisch` kommt an (alle 5 s, Werte wie im HMI).

### Phase B – COP

1. Modbus vom PC: `modpoll -m tcp -a 1 -r 1 -c 32 -t 3:float -f 192.168.178.15` (oder `mbpoll … -B -1`) → Werte = Sharky-Display (Korrektur aus Schritt 2: `-f` für Big-Endian-Floats, `-c` zählt Floats).
2. SPS-Werte vs. Sharky-Display (Energie, Durchfluss, Temperaturen); Live-P_th vs. Register „Leistung“; COP 3,3–5,4.
3. Fehlerfall: Gateway abziehen → nach 180 s `meterOk` FALSE, Log-Eintrag, COP „–“, Zustandsmaschine unbeeinflusst.
4. Tageswechsel → `copToday` neu.
5. HMI und Grafana zeigen die COP-Werte.

## Umsetzungsnotizen

(von den Umsetzungs-Sessions zu ergänzen)

### Schritt 1 (2026-12-09)

Alle 7 URLs ließen sich laden. Jede PDF ist lesbar und das Modell im Text bestätigt:

| Datei | Sprache | Seiten |
|---|---|---|
| `doc/Komponenten/Stromzaehler/B+G_E-Tech_DRT428DC-V3_Datenblatt.pdf` | DE | 1 |
| `doc/Komponenten/Stromzaehler/B+G_E-Tech_DRT428DC-MID_Anleitung.pdf` | DE | 2 |
| `doc/Komponenten/Waermezaehler/PolluCom_E_Einbau-und-Betriebsanleitung_MH1110DE.pdf` | DE | 8 |
| `doc/Komponenten/Waermezaehler/PolluCom_E-S_Technisches_Datenblatt.pdf` | DE | 4 |
| `doc/Komponenten/Waermezaehler/PolluCom_E-S_Nutzerinformation.pdf` | DE | 1 |
| `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_Installation_and_User_Guide_EN.pdf` | EN | 70 |
| `doc/Komponenten/Waermezaehler/Sharky775/SHARKY_775_Modbus_RTU_Modul_Userguide_EN.pdf` | EN (12/2023) | 26 |

Erkenntnisse für die folgenden Schritte:
- DRT428DC-V3 laut Datenblatt: S0 nach DIN EN 62053-31 Klasse A, **2000 Imp./kWh, Impulslänge 30 ms**, S0-Klemmen max. 0,8 mm². Laut MID-Anleitung derselben Baureihe: S0 **max. 27 V DC / 20 mA, max. Kabellänge 20 m**. Die 24-V-Beschaltung an der EL1008 passt damit. Die Klemmennummern stehen auf dem Gerät bzw. im Anschlussschema des Datenblatts; vor dem Verdrahten am Zähler prüfen.
- PolluCom E Anleitung: qp 2,5 = **Baulänge 130 mm**, Anschlussverschraubung R ¾" (bestätigt die Angabe des Nutzers). Optionen: M-Bus (EN 13757-3), Mini-Bus, Fernzählimpulse.
- Sharky-Guide: Der PDF-Titel nennt „Version 2.2 / SW F02_00“, die URL „2.75 / F03_003“. Der Inhalt ist der Installation & User Guide; die Messraten-Tabelle (Seite 11) und die Modulangaben sind dieselben wie im Abschnitt Fakten.
- Die deutsche Fassung des Modbus-Userguides (2025) gibt es bei Diehl nur mit Login. Abgelegt ist deshalb die englische Fassung 12/2023.

### Schritt 2 (2026-12-09)

Neu: `doc/COP-Messung.md`. Geändert: `doc/Detaillierter-Klemmenplan.md` (Version 1.2, Term 18 CH2), `CLAUDE.md` (Abschnitt „Energie/COP“).

Erkenntnisse und Entscheidungen:
- **S0-Polung:** Klemme 20 = S0+, Klemme 21 = S0−. Das steht so im Anschlussschema des V3-Datenblatts und der MID-Anleitung.
  Eingebaut ist der V3 (Foto). Es gelten also **2000 Imp./kWh / 30 ms**. Die 1000 Imp./kWh / 90 ms der MID-Anleitung gelten nicht.
- **EL1008 ist 1-Leiter-Technik:** Sie hat keine 24-V-Klemmstelle. Die +24 V für Kl. 20 müssen aus dem DR-4524 kommen, weil der Eingang sich auf dessen 0-V-Powerkontakte bezieht.
  Kanal 2 = Klemmstelle 5 (Beckhoff-Belegung: links Eingänge 1/3/5/7, rechts 2/4/6/8). Ein Vorwiderstand ist nicht nötig (3 mA ≪ 20 mA).
- **P_el-Anzeigeschwelle:** Wegen des 60-s-Timeouts aus Schritt 3 (jetzt 3a) erscheint P_el < 30 W als 0. Die Energie zählt trotzdem.
- **Verifikation 4 korrigiert:** modpoll liest 32-Bit-Werte standardmäßig mit vertauschter Wortreihenfolge. Für den Sharky (Big-Endian) braucht es `-f` (mbpoll: `-B`).
  Mit `-t 3:float` zählt `-c` Floats, also `-c 32` = 64 Register.
- **Für Schritt 4:**
  - Einheiten-Codes prüfen: Adr. 7 = 3 (kWh), 27 = 34 (kW), 37 = 27 (m³/h). Der Zähler kann auch MWh oder GJ liefern.
    Bei Abweichung `meterOk := FALSE` mit Log, oder umrechnen.
  - Diehl empfiehlt Int32 + Koeffizient statt Float. Für ±5 % genügt Float.
  - Der Koeffizient (Adr. 2) zeigt die Energieauflösung. Bei 1 kWh ist der Zyklus-COP kurzer Zyklen grob.
  - Fehlercode 0x0100 = Modul erreicht den Zähler nicht, 0x0010 = E-5 (Update-Periode zu kurz).
- **Gateway-Speicher-Modus:** Ab Werk ist das Waveshare ein „Storage-type gateway“. Es kann bei Modulausfall weiter gepufferte Werte liefern, dann greift der Modbus-Timeout nicht.
  In Schritt 8 abschalten (in `doc/COP-Messung.md` 5.2 beschrieben).
  Geht das nicht, sollte Schritt 4 zusätzlich „eingefrorene“ Werte erkennen (z. B. Durchfluss/Temperaturen über `heatMeterTimeoutSec` exakt unverändert, während der Verdichter läuft).
- **Gateway-Versorgung:** Das Waveshare-Wiki nennt 9–24 V DC. Der DR-4524 liefert nominal 24 V, also an der Obergrenze.
  In Schritt 8 vor dem Anschließen das Typenschild prüfen und die DR-4524-Ausgangsspannung messen.
  Default-IP 192.168.1.200 (nach Werksreset .254), Modus „Modbus TCP<-->RTU“ → Port 502 automatisch.
  Das Wiki sagt nichts zu einem eingebauten 120-Ω-Abschluss. Deshalb sind 2 externe Widerstände eingeplant.
- **RS485:** Diehl 90 (+) → Gateway A, 91 (−) → B. Den Schirm laut Diehl nicht auflegen. Keine GND-Ader, weil das Modul isoliert ist.
- **`CLAUDE.md`:** Der Verweis auf die nicht vorhandene `doc/Klemmen-Zusammenfassung.md` ist auf `doc/Detaillierter-Klemmenplan.md` korrigiert. Die Liste „Key Components“ ist sonst unverändert (8 PT1000 / 8 DI waren schon vorher veraltet).

### Beschaffung Wärmezähler (2026-12-10, Schritt 8 teilweise)

Bestellt: gebrauchter **Sharky 775, Art.-Nr. 3057150**, Bj. 2018, eBay (gewerblicher Händler), 79,20 €. Details, Prüfliste bei Lieferung und Einbaumaße stehen in `doc/COP-Messung.md` Abschnitt 2.

Erkenntnisse:
- **Keine allgemeingültige Bestellnummer:** Die Diehl-Artikelnummern (30xxxxx) stehen für komplette Konfigurationen. Für DN20/130 mm/qp 2,5 kursieren mehrere Nummern (u. a. 3068336, 3063422, 3063433).
  Einen öffentlichen Bestellschlüssel gibt es nicht. Diehl verkauft nur über Fachhändler. Die Bestellangaben für ein Neugerät stehen in `doc/COP-Messung.md` 2.4.
- **Vergleich mit dem Alternativangebot 3040222** (Bj. 2013, „Hydrometer“, 99 €): Gewählt wurde der jüngere Zähler wegen der Batterie-Restlaufzeit, des geringeren Risikos bei der Modbus-Modul-Kompatibilität (keine Mindest-Firmware dokumentiert) und des Preises.
  E-7 auf dem Foto des Alternativangebots bedeutet „Luft in der Messstrecke“, bei leerem Zähler normal.
- **Batterie:** Die Standardversion hat eine A-Zelle (bis 11–12 Jahre). Bei A-Zelle erlaubt das Handbuch nur alle 3 min eine Auslesung.
  Deshalb bei Lieferung prüfen und entweder eine neue D-Zelle einsetzen (Q9 bleibt gültig) oder die Update-Periode auf 1800 stellen.
  Für Schritt 4 hat das keine Folgen: Das Modul antwortet jederzeit aus seinem Puffer, nur `meterLastUpdate` ändert sich seltener.
- **Einheit MWh:** Der Zähler zeigt MWh mit 3 Nachkommastellen. Schritt 4 muss den Einheiten-Code (Adr. 7 = 4) auswerten und auf kWh umrechnen (in Schritt 4 ergänzt).
- **Einbauort:** Im Auslieferungszustand ist Rücklauf („Outlet“) eingestellt. Umstellen ist insgesamt 8-mal möglich, laut Handbuch vor dem Befüllen. Beim gebrauchten Zähler in Schleife 3 prüfen.
- **Modbus-Modul:** Diehl-Art.-Nr. 3071008 bzw. 3071093 (französische Händler, z. B. Comptoir des Pros 156,96 € netto). Die passende Nummer beim Händler bestätigen lassen.
- **Unterlagen:** Der Nutzer hat die deutsche Installations- und Bedienungsanleitung abgelegt (`doc/Komponenten/Waermezaehler/Sharky775/Ultraschall Energiezaehler SHARKY 775 - Betriebsanleitung.pdf`, SW F04-004, 10/2019, 69 Seiten), dazu das Bildschirmfoto des Angebots.
- **Lage von Term 18** (Nachtrag zu Schritt 2): 6. Klemme rechts vom CX5110 laut `HeatpumpSPS.tsproj`, die rechte der beiden EL1008.
  In `doc/COP-Messung.md` 3.1 und im Klemmenplan (Version 1.3) ergänzt.

### Planänderung 2026-12-10: Strommessung zuerst

Grund: Der Wärmezähler ist noch nicht geliefert, und offen ist, ob das Modbus-Modul beschaffbar ist. Die Strommessung geht deshalb zuerst live (Grilling Q18–Q31).

- Neu gegliedert: Phase A (3a–3d), Entscheidungspunkt E, Phase B (4–8, zurückgestellt). Die alte Schritt-3-Beschreibung ist auf 3a reduziert (nur Strom-Felder).
  Die Wärme-/COP-Felder und -Parameter sind in die Schritte 4 und 5 gewandert.
- Persistenz getrennt: `electricMeterPersistent` (3a) und `copPersistent` (5) statt eines gemeinsamen `energyPersistent`.
- `FB_Energy` und der MAIN-Aufruf kommen schon in 3a. `electricMeterSetReading` ist LREAL statt REAL, weil REAL bei Zählerständen über 100 000 kWh zu ungenau wird.
- Angepasst: `doc/COP-Messung.md` (Stand, 2.3, 3.1, 5.3, 6, 7) und `CLAUDE.md` (Energie/COP).
- **HMI-Fix `pressureLowMin`** (`../HeatpumpHMI`, Branch `feature/cop-messung`, Commit 1d44647, gepusht):
  - In `Contents/Settings.content` fehlte `|BindingMode=TwoWay`, der Wert ließ sich im HMI nicht ändern.
  - Zusätzlich war die Eingabegrenze `min-value` 0,8. Sie stammt aus der Zeit, als der SPS-Default 1,4 bar war. Seit Commit 966d1ec (2026-03-18) ist der Default 0,4 bar.
    Mit TwoWay könnte das HMI einen Wert unter 0,8 auf 0,8 korrigieren und zurückschreiben. Dann würde die Niederdruck-Abschaltschwelle unbemerkt steigen.
    Deshalb ist `min-value` auf 0,2 gesenkt (max. 2,2 unverändert) und der falsch kopierte Tooltip korrigiert.
  - Wirkt erst, wenn der Nutzer das HMI in XAE veröffentlicht (geht auch zusammen mit 3b).

### Schritt 3a (2026-12-10)

Neu: `DUTs/ST_Energy.TcDUT`, `DUTs/ST_ElectricMeterPersistent.TcDUT`, `POUs/energy/FB_ElectricMeter.TcPOU`, `POUs/energy/FB_Energy.TcPOU`.
Geändert: `ST_Sensor` (`s0PulseElectricMeter AT %I*`), `ST_ProcessData` (`energy`), `ST_ConfigValues` (`s0PulsesPerKWh`, `electricMeterSetReading`), `GVL` (`electricMeterPersistent` im PERSISTENT-Block), `MAIN` (`fbEnergy(pd := pd);` nach `fbProcessdata`), `Heatpump.plcproj` (4 Dateien, Ordner `POUs\energy`).
Doku: `doc/COP-Messung.md` 6 (Formeln wie umgesetzt), `CLAUDE.md` (MAIN-Baum, DUT-Anzahl).

Abweichungen und Entscheidungen:
- **`pd` als `REFERENCE TO ST_ProcessData` in VAR_INPUT** statt VAR_IN_OUT: So macht es `FB_ProcessData` tatsächlich; der Plan hatte das Muster falsch beschrieben.
- **P_el-Messfenster von Impuls zu Impuls** (≥ 30 s) statt eines festen Zeitfensters: kein ±1-Impuls-Fehler, P_el ändert sich alle ≈ 30 s.
- **Zusätzlich: Abfall ohne Impulse.** Ohne diese Regel zeigte P_el nach dem Abschalten bis zu ≈ 60 s lang noch die Betriebsleistung, auch in InfluxDB.
  Jetzt gilt die physikalische Obergrenze (Energie eines Impulses / Zeit seit dem letzten Impuls), sobald sie unter die Hälfte des Fensterwerts fällt.
  Die Hälfte statt des vollen Werts, weil sonst normale Schwankungen des Impulsabstands P_el um einige Prozent nach unten ziehen (in der Simulation sichtbar).
- **Neue `ST_ConfigValues`-Parameter am Strukturende** (nicht vor „Limits“ wie bei den Wasserstand-Parametern): Die Struktur ist persistent.
  Am Ende angehängt behalten die vorhandenen Einträge, auch die Druck-Grenzwerte, ihre Lage. Das gilt für jede Art der Wiederherstellung. Kommentar im Code ergänzt.
- **Abgleich-Log** mit `LREAL_TO_FMTSTR` (Tc2_Utilities, im Projekt referenziert, bisher nicht benutzt).
- `s0PulsesPerKWh = 0`: keine Division; Zählerstand und P_el bleiben stehen, ein Abgleich bleibt offen, bis der Wert wieder > 0 ist.

Prüfung ohne TwinCAT (Linux):
- XML aller TcPOU/TcDUT/TcGVL und `Heatpump.plcproj` wohlgeformt, alle `Compile`-Pfade vorhanden, keine doppelten GUIDs.
- Die Logik von `FB_ElectricMeter` wurde 1:1 in Python nachgebildet (10-ms-Zyklus, TON/R_TRIG-Verhalten) und mit 13 Szenarien geprüft, alle bestanden:
  2,5 kW stationär exakt; Zählerstand = echte Energie ± 1 Impuls; nach dem Abschalten 0,89 kW nach 2 s und 0,18 kW nach 10 s; Standby 40 W → 0,04 kW; 20 W → 0;
  Anlauf; Abgleich auf 6171,73 kWh (Parameter danach 0, Log-Eintrag, zählt weiter); `s0PulsesPerKWh = 0`; Schwankung 2,2/2,8 kW → 2,49–2,52 kW.
  Gegenprobe: Ohne Abfallregel, ohne Timeout oder ohne den Faktor ½ schlagen die passenden Szenarien fehl.

Nutzer-Aktionen in XAE:
1. **Vor dem Download** die aktuellen Settings-Werte notieren (Screenshot der HMI-Seite Settings). `ST_ConfigValues` ist persistent und wurde erweitert.
   Falls TwinCAT die gespeicherten `configValues` dabei verwirft, gelten die Defaults aus dem Code. Dann die notierten Werte wieder eintragen.
2. Projekt bauen. Erwartet: keine Fehler. Besonders prüfen: `LREAL_TO_FMTSTR` wird gefunden (Tc2_Utilities).
3. I/O: `MAIN.pd.sensor.s0PulseElectricMeter` mit Term 18 (EL1008) Channel 2 Input verknüpfen.
4. Konfiguration aktivieren, einloggen, Download.
5. Online prüfen: `MAIN.pd.energy` und `GVL.electricMeterPersistent.pulseCount` (zählt erst nach der S0-Verdrahtung aus 3d).
   Abgleich vorerst in XAE (`GVL.configValues.electricMeterSetReading` schreiben), bis das Settings-Feld aus 3b da ist.
6. **Hinweis für 3d:** Persistente Daten sichert TwinCAT beim geordneten Herunterfahren.
   Ob ein Stromausfall Impulse kostet, hängt von der USV-/NOVRAM-Ausstattung des CX ab. Nach dem ersten Spannungsausfall den Zählerstand mit dem Display vergleichen und bei Bedarf neu abgleichen.

### Verifikation 3a unter Windows (2026-12-10)

Auf dem Windows-Rechner ist TwinCAT XAE 3.1.4024.62 installiert (TcXaeShell, COM `TcXaeShell.DTE.15.0`). Claude hat das Projekt ohne Oberfläche über das Automation Interface gebaut (PowerShell, STA, mit COM-Message-Filter):
- Lösung öffnen, PLC-Projekt über `LookupTreeItem("TIPC^Heatpump").NestedProject` holen.
  Der Knoten heißt in der deutschen XAE „Heatpump **Projekt**“, deshalb findet `LookupTreeItem("TIPC^Heatpump^Heatpump Project")` nichts.
- `CheckAllObjects()` = **True**, `SolutionBuild.Build` → **0 fehlgeschlagene Projekte**.
- Gegenprobe an einer Kopie mit eingebautem Fehler (undeklarierte Variable in `FB_ElectricMeter`): `CheckAllObjects()` = False, Build schlägt fehl. Die Prüfung greift also wirklich.
- Einschränkung: Die Fehlerliste (`ErrorList.ErrorItems`) bleibt ohne Oberfläche leer. Fehlertexte und Warnungen liefert dieser Weg nicht, nur gut/schlecht.
- Der Build hat `Heatpump/Heatpump.tmc` (neuer Hash) und `HeatpumpSPS.tsproj` aktualisiert.
  In der `.tsproj` steht jetzt `MAIN.pd.sensor.s0PulseElectricMeter` im Prozessabbild, das `AT %I*` wird also erkannt. Beide Dateien sind mit committet.
  Offen bleiben die Verknüpfung mit Term 18 Kanal 2 und das Aktivieren (Nutzer).
- **Nachtrag 2026-12-10, Nutzer in XAE:** `MAIN.pd.sensor.s0PulseElectricMeter` mit Term 18 (EL1008) Channel 2 Input verknüpft, Konfiguration aktiviert, Download, online geprüft.
  Alle Werte wie erwartet (`pd.energy` = 0, `electricMeterPersistent` = 0, `s0PulsesPerKWh` = 2000), die vorhandenen `configValues` blieben erhalten.
  Hinweis für künftige Anleitungen: Die Überwachungsliste liegt unter **SPS → Fenster → Überwachen 1**, nicht unter „Ansicht“.

### Schritt 3b (2026-12-10)

Repo `../HeatpumpHMI`, Branch `feature/cop-messung`.
- `Contents/Dashboard.content`: Strom-Kachel unten links. Labels „Leistung el.:“ / „Stromzähler:“ (left 20, w 150, rechtsbündig, 18 px, Farbe wie die Komponenten-Labels `rgba(255,208,208)`).
  Werte (left 178, w 140, 20 px, weiß, linksbündig) mit `{0|.2f} kW` bzw. `{0|.1f} kWh`. Zeilen bei y = 490 und 522.
- `Contents/Settings.content`: linke Spalte y = 516: Label „Stromzähler abgleichen“, `TcHmiNumericInput` (w 100, 2 Nachkommastellen, min 0, max 999999, TwoWay) auf `GVL.configValues.electricMeterSetReading`, Einheit „kWh“.

Abweichungen und Erkenntnisse:
- **Symbol-Mapping nötig (fehlte im Plan):** Das HMI greift nur auf PLC-Symbole zu, die in `Server/TcHmiSrv/TcHmiSrv.Config.default.json` einzeln gemappt sind.
  Die drei Symbole `PLC1.MAIN.pd.energy.powerElectric` (REAL), `PLC1.MAIN.pd.energy.energyElectricTotal` (LREAL) und `PLC1.GVL.configValues.electricMeterSetReading` (LREAL) sind dort an beiden Stellen eingetragen: Symboldefinition und Zugriffsliste, jeweils alphabetisch, im Format der vorhandenen Einträge.
  Für Schritt 6 gilt das genauso.
- **Platz der Kachel:** Laut Screenshot `doc/Screenshots_2026_mit_Zwischenkreis/WP_ZK_34_Grad.png` verläuft die Kältekreis-Leitung bei x ≈ 380 nach unten. Die Kachel bleibt deshalb bei x 20–318 und nicht bis 690 wie im Plan angenommen.
  Für die COP-Kachel (Schritt 6) ist rechts davon im SVG kaum Platz. Dort muss vorher im Designer ein Ort gesucht werden (z. B. unter der Strom-Kachel oder zwischen Leitung und `Textblock_infotext`).
  Die roten COP-Texte im Screenshot sind eine nachträgliche Bildanmerkung, kein HMI-Inhalt.
- **Prüfung ohne Designer:** JSON gültig, keine doppelten Control-IDs, `<div>` ausgeglichen. `MSBuild HeatpumpHMI.hmiproj` (TcXaeShell-MSBuild) läuft mit 0 Warnungen und 0 Fehlern.
  Er prüft aber im Wesentlichen die Paketierung, nicht die Bindungen und nicht die Optik.

Nutzer-Aktionen:
1. Zuerst 3a auf die SPS bringen (bauen, verknüpfen, aktivieren), sonst kennt der HMI-Server die neuen Symbole nicht.
2. HMI-Projekt in XAE öffnen. Dashboard und Settings im Designer gegen das Hintergrundbild prüfen und Positionen bei Bedarf verschieben.
   Im Mapping-Dialog prüfen, dass die drei neuen Symbole ohne Fehler aufgelöst werden.
3. HMI veröffentlichen, unter http://192.168.178.14:1010/ prüfen: Kachel zeigt Werte, Eingabe eines Zählerstands springt nach dem Abgleich auf 0 zurück, Log-Eintrag erscheint. Mit dem Veröffentlichen wirkt auch der `pressureLowMin`-Fix.

### Zählerstand-Abgleich entfernt (2026-12-10)

Auf Wunsch des Nutzers: Das Feld „Stromzähler:“ macht das Dashboard unübersichtlich, und der einzustellende Offset ist fehleranfällig.
- SPS: `ST_Energy.energyElectricTotal`, `ST_ElectricMeterPersistent.offsetKWh` und `ST_ConfigValues.electricMeterSetReading` gelöscht, ebenso Abgleich und Zählerstand-Berechnung in `FB_ElectricMeter`.
  `pulseCount` bleibt; der COP (Schritt 5) rechnet ΔE_el aus `pulseCount / s0PulsesPerKWh`, ein absoluter Zählerstand ist dafür nicht nötig.
- HMI: Dashboard „Stromzähler:“ (Label + Wert), Settings „Stromzähler abgleichen“ (Label, Eingabe, „kWh“) und beide Symbole in `TcHmiSrv.Config.default.json` entfernt.
- InfluxDB (3c): nur noch `LeistungElektrisch`.
- Hinweis zum Download: `ST_ElectricMeterPersistent` und `ST_ConfigValues` sind persistent und haben sich geändert. TwinCAT kann dabei gespeicherte Werte verwerfen (`pulseCount`, schlimmstenfalls `configValues`) → vorher die `configValues` notieren und danach prüfen.

### Merge SPS/HMI und Schritt 3c (2026-12-10)

- Auf Auftrag des Nutzers sind `HeatpumpSPS` (Fast-Forward) und `../HeatpumpHMI` schon vor der Inbetriebnahme nach `master` gemergt und gepusht. `feature/cop-messung` ist dort lokal und remote gelöscht.
- **HMI-Merge mit Konflikten:** Der HMI-Feature-Branch war von einem Stand vom März (22f641c) abgezweigt. Ihm fehlten 7 Commits aus `master` (u. a. Wasserstandsanzeige, `Dashboard8.svg`, neu formatiertes Dashboard).
  Aufgelöst mit Dashboard und Settings aus `master`, darauf die zwei Elemente der Leistungskachel (links 23, oben 514) und der korrigierte `pressureLowMin`-Tooltip. TwoWay und min 0,2 waren in `master` schon vorhanden (max dort 2,5).
  Die Lage der Kachel gegenüber den Linien in `Dashboard8.svg` muss der Nutzer im Designer prüfen.
- **3c:** `../HeatpumpInfluxDb/heatpump.cpp`, `initVars()`: neuer Abschnitt „Energie“ mit `LeistungElektrisch` → `MAIN.pd.energy.powerElectric` (`"float"`). Sonst keine Änderung nötig.
  Nutzer-Aktion: auf dem Pi (192.168.178.84) pullen, `ninja -C build`, `sudo systemctl restart heatpump`, in `journalctl -u heatpump -f` auf `LeistungElektrisch` prüfen.
  Vorher muss die SPS mit `pd.energy` laufen (3a ist aktiv), sonst schlägt das Lesen des Symbols fehl und der ganze Datensatz geht verloren.
