# UMSETZUNGSPLAN – COP-Messung online in SPS, HMI und InfluxDB

Branch: `feature/cop-messung` (in jedem betroffenen Repo: `HeatpumpSPS`, `../HeatpumpHMI`, `../HeatpumpInfluxDb`)
Erstellt: 2026-12-09 (Grilling-Session)

## Status

| Schritt | Inhalt | Repo | Voraussetzung | Status |
|---|---|---|---|---|
| 1 | Manuals herunterladen | SPS | – | ☑ erledigt 2026-12-09 |
| 2 | Dokumentation (Konzept, Klemmenplan, CLAUDE.md) | SPS | – | ☑ erledigt 2026-12-09 |
| 3 | SPS: Datenstrukturen + Strommessung S0 | SPS | – | ☐ offen |
| 4 | SPS: Wärmezähler per Modbus TCP | SPS | 3 | ☐ offen |
| 5 | SPS: COP-Rechnung + Einbindung MAIN | SPS | 3, 4 | ☐ offen |
| 6 | HMI: Dashboard-Kachel + Settings | HMI | 3–5 | ☐ offen |
| 7 | InfluxDB-Brücke erweitern | InfluxDb | 3–5 | ☐ offen |
| 8 | Hardware-Bestellung + Inbetriebnahme (Nutzer) | – | 1–7 | ◐ Wärmezähler bestellt 2026-12-10 (Sharky 775 3057150, gebraucht); Rest offen |

## Arbeitsregeln für jede Umsetzungs-Session

1. Diese Datei vollständig lesen; nur den beauftragten Schritt umsetzen.
2. Im betroffenen Repo auf `feature/cop-messung` arbeiten (anlegen von `master`, falls nicht vorhanden).
3. Vorhandene Muster wiederverwenden (siehe „Fakten“); TcPOU/TcDUT-XML-Aufbau, GUIDs und `Heatpump.plcproj`-Einträge an bestehenden Dateien orientieren.
4. TwinCAT kann unter Linux nicht kompiliert werden → am Ende auflisten, was der Nutzer in XAE bauen/verknüpfen/prüfen muss.
5. Am Ende: Status-Tabelle aktualisieren (☑ + Datum), unter „Umsetzungsnotizen“ Abweichungen/Erkenntnisse ergänzen, lokal committen „COP Schritt N: …“ (kein Push), Ergebnis kurz berichten.

## Kontext

Bisher wird der COP manuell aus abgelesenen Strom- und Wärmezählerständen berechnet (gelöschte `doc/COP-Berechnung.xlsx`, abrufbar mit `git show c18fe0f^:doc/COP-Berechnung.xlsx`; COP 3,3–5,4). Neu werden beide Zähler an die SPS (CX5110) angebunden; Live-COP und Perioden-COP erscheinen im TwinCAT-HMI und über die ADS→InfluxDB-Brücke in Grafana. Der alte Wärmezähler (Metrona PolluCom E/S, ~2009, mechanisch) wird ersetzt.

## Entscheidungen (Grilling 2026-12-09)

| # | Thema | Entscheidung |
|---|-------|-------------|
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
  - `GVL.configValues` (`VAR_GLOBAL PERSISTENT`, `Heatpump/GVLs/GVL.TcGVL`)
  - `GVL.fbLocalTime` (FB_LocalSystemTime, in `POUs/MAIN.TcPOU` aufgerufen; `bValid`, `systemTime`)
  - `LogMessage(E_LogType.INFO|WARNING|ERROR, s1, s2)` (`POUs/utils/LogMessage.TcPOU`)
  - Raw-IO `AT %I*` in `DUTs/ST_Sensor.TcDUT`; Aktoren `pd.actor.operatingStateCompressor` / `operatingStateWaterPump`
  - MAIN: `fbProcessdata(pd := pd); fbStateMachine(pd := pd);`
  - HA-Eingabe-Muster: `GVL.waterLevelFromHA` + Watchdog in `FB_Processdata.TcPOU:37-47`
  - Bibliotheken bisher: Tc2_Math, Tc2_Standard, Tc2_System, Tc2_Utilities, Tc3_Module (`Heatpump.plcproj:176-240`)
- HMI (`../HeatpumpHMI`): `Contents/Dashboard.content` (Hintergrund `Images/Dashboard7.svg`, absolut positionierte TcHmiTextblocks, z. B. Zeile 177 `%f%FormatString('{0|.1f} °C',%s%PLC1.MAIN.pd.sensor.temperatureFlow%/s%)%/f%`), `Contents/Settings.content` (`%s%PLC1.GVL.configValues.x|BindingMode=TwoWay%/s%`).
- InfluxDB-Brücke (`../HeatpumpInfluxDb/heatpump.cpp`): `initVars()` mit `PdVariable{isTag, name, spsPath, type("float"|"bool"), …}`, liest alle 5 s, Measurement `WP`, Bucket `heatpump`; systemd-Service auf Pi 192.168.178.84 (README).

## Schritt 1 – Manuals herunterladen

Jeden Download in einem eigenen leeren Scratch-Ordner prüfen (pdfinfo/pdftotext: lesbar, richtiges Modell im Text), dann ablegen. Deutsch bevorzugt, sonst Englisch. Nicht ladbare URL → Alternative suchen, in Umsetzungsnotizen vermerken.
- `doc/Komponenten/Stromzaehler/`:
  - DRT428DC-V3: `https://shop.erene.de/media/3b/9b/9e/1658650567/drt428dcv3.pdf`
  - ergänzend DRT428DC-MID-Handbuch (S0-Klemmen): `https://data.xn--stromzhler-v5a.eu/manuals/bg_drt428dc-mid.pdf`
- `doc/Komponenten/Waermezaehler/`:
  - PolluCom E Einbau-/Betriebsanleitung: `https://www.mvv-netze.de/fileadmin/user_upload_mvv-netze/Dokumente/energie_beziehen/messen_und_zaehlen/fernwaerme_4/Bedienungsanleitung_PolluCom_E.pdf`
  - Technisches Datenblatt PolluCom E/S: `https://www.brunata-metrona.de/downloads/allgemein/alle/BRUNATA_Waermezaehler_PolluCom_E-S_Technisches_Datenblatt.pdf`
  - Nutzerinformation: `https://www.brunata-metrona.de/downloads/allgemein/alle/BRUNATA_Waemezaehler_PolluComE_Nutzerinformationen.pdf`
- `doc/Komponenten/Waermezaehler/Sharky775/`:
  - Installation & User Guide: `https://www.sensors.nl/wp-content/uploads/2023/01/SHARKY_775_InstallationandUserGuide_2.75_EN_SW_Version-F03_003-1.pdf`
  - Modbus-RTU-Modul Userguide: `https://www.diehl.com/cms/files/20231204_Userguide_ModbusRTU_EN.pdf?download=1` (DE-Version 2025 nur mit Login)

**Fertig wenn:** PDFs liegen in den Ordnern, jede ist geprüft.

## Schritt 2 – Dokumentation

- Neu `doc/COP-Messung.md`: Konzept/Datenfluss, Stückliste (Schritt 8), Verdrahtung (S0+ an 24 V, S0− an Term 18 CH2; RS485 A/B verdrillt, 120 Ω an beiden Enden), Modbus-Registertabelle (siehe Fakten), Modul- und Gateway-Konfiguration, Formeln (Schritt 5), Inbetriebnahme-Checkliste (Verifikation).
- `doc/Detaillierter-Klemmenplan.md`: Term 18 CH2 = `s0PulseElectricMeter` (Tabellen + Abschnitt 9), Zusammenfassung DI 9→10, Änderungshistorie.
- `CLAUDE.md`: kurzer Abschnitt „Energie/COP“ (Datenfluss, Strukturen `pd.energy`, `GVL.energyPersistent`, Verweis auf `doc/COP-Messung.md`).

**Fertig wenn:** Doku konsistent mit diesem Plan.

## Schritt 3 – SPS: Datenstrukturen + Strommessung S0

- `DUTs/ST_Sensor.TcDUT`: `s0PulseElectricMeter AT %I* : BOOL;`
- Neu `DUTs/ST_Energy.TcDUT`, als `energy : ST_Energy` in `ST_ProcessData`: `powerElectric`, `powerThermal`, `copLive`, `copLiveValid`, `energyElectricTotal` (LREAL kWh), `energyThermalTotal` (LREAL kWh, WMZ), `flowRate` (m³/h), `meterTempFlow`, `meterTempReturn`, `meterPower`, `meterOk`, `meterErrorCode`, `meterLastUpdate`, `copLastCycle`, `copToday`, `copMonth`, `copYear`, `calibrationFactor`.
- Neu `DUTs/ST_EnergyPersistent.TcDUT` + in `GVL` `VAR_GLOBAL PERSISTENT energyPersistent : ST_EnergyPersistent;`: S0-Impulszähler (ULINT), Offset kWh, Periodenstartwerte el/th für Zyklus/Tag/Monat/Jahr, letzte Tag/Monat/Jahr-Kennung, Kalibrierfaktor (Init 1.0).
- `DUTs/ST_ConfigValues.TcDUT` ergänzen (mit Defaults): `s0PulsesPerKWh` (2000), `heatMeterIp` STRING(15) ('192.168.178.15'), `heatMeterUnitId` (1), `heatMeterPollSec` (10), `heatMeterTimeoutSec` (180), `copSettlingSec` (300), `electricMeterSetReading` (REAL; >0 → Offset so setzen, dass Zählerstand = Eingabe, danach 0).
- Neu `POUs/energy/FB_ElectricMeter.TcPOU`: R_TRIG auf S0, Zähler, `energyElectricTotal = Offset + Impulse/s0PulsesPerKWh`, P_el aus Impulsabstand (gleitend ~30 s), P_el → 0 wenn > 60 s kein Impuls.
- Alle neuen Dateien in `Heatpump.plcproj` eintragen (neue GUIDs).

**Fertig wenn:** Code + Doku-Hinweis; Nutzer-Aktion: in XAE bauen, `s0PulseElectricMeter` mit Term 18 CH2 verknüpfen, aktivieren.

## Schritt 4 – SPS: Wärmezähler per Modbus TCP

- Bibliothek `Tc2_ModbusSrv` in `Heatpump.plcproj` referenzieren. Nutzer-Aktion: prüfen, ob TF6250-Runtime (CE-Paket) auf dem CX installiert ist.
- Neu `POUs/energy/FB_HeatMeterModbus.TcPOU`: alle `heatMeterPollSec` `FB_MBReadInputRegs` (Adr. 0, 64 Reg.) und Adr. 164 (1 Reg.) an `heatMeterIp:502`, Unit-ID `heatMeterUnitId`; Big-Endian-Floats dekodieren; Einheiten-Codes auswerten (Zähler 3057150 liefert Energie in MWh → × 1000); Werte in `pd.energy`; `meterOk := FALSE` nach `heatMeterTimeoutSec` ohne gültige Antwort oder bei Fehlercode ≠ 0; Flanken → `LogMessage` bei Ausfall/Wiederkehr.

**Fertig wenn:** Code; Test erst mit Hardware (Schritt 8).

## Schritt 5 – SPS: COP-Rechnung + Einbindung

- Neu `POUs/energy/FB_CopCalculator.TcPOU`:
  - Live: `P_th = k × 1,15 × flowRate × (pd.sensor.temperatureFlow − pd.sensor.temperatureReturn)` [kW]; `copLive = P_th / P_el`; gültig nur wenn Verdichter seit ≥ `copSettlingSec` an, `meterOk`, P_el > 0,3 kW.
  - Zyklus: Start = steigende Flanke `pd.actor.operatingStateCompressor`; Ende = Verdichter und `operatingStateWaterPump` aus. `copLastCycle = ΔE_th(WMZ) / ΔE_el`.
  - Selbstkalibrierung am Zyklusende: `k_neu = ΔE_th(WMZ) / ∫P_th_unkorrigiert dt`, nur wenn ΔE_th ≥ 5 kWh; begrenzt 0,8–1,2; EMA α = 0,3; persistent.
  - Perioden: Tag/Monat/Jahr-Wechsel über `GVL.fbLocalTime.systemTime` (nur bei `bValid`); Startwerte persistent; COP = ΔE_th / ΔE_el (inkl. Standby); bei ΔE_el < 0,1 kWh kein Wert.
- Neu `POUs/energy/FB_Energy.TcPOU` (ruft die drei FBs); `MAIN`: `fbEnergy(pd := pd);` nach `fbProcessdata`. Keine Rückwirkung auf `FB_StateMachine`.

**Fertig wenn:** Code; Nutzer-Aktion: in XAE bauen, Online-Werte prüfen.

## Schritt 6 – HMI (`../HeatpumpHMI`, eigener Branch)

- `Contents/Dashboard.content`: Kachel mit Textblöcken P_el, P_th (kW, 1 Nachkommastelle), Live-COP (2 Nachkommastellen, „–“ wenn `copLiveValid` FALSE), COP Zyklus/heute/Monat/Jahr; Status-Ellipse grün/rot an `pd.energy.meterOk`.
- `Contents/Settings.content`: `electricMeterSetReading`, `heatMeterIp`, `copSettlingSec` (TwoWay).

**Fertig wenn:** Nutzer hat HMI in XAE veröffentlicht und unter http://192.168.178.14:1010/ geprüft.

## Schritt 7 – InfluxDB-Brücke (`../HeatpumpInfluxDb`, eigener Branch)

- In `readVariables()` Typ `"double"` ergänzen (`AdsVariable<double>`) für LREAL-Zählerstände.
- `initVars()` Felder: `LeistungElektrisch`, `LeistungThermisch`, `COP` (0 wenn ungültig), `COP_gueltig` (bool), `EnergieElektrisch` (double), `EnergieWaerme` (double), `Durchfluss`, `WMZ_Vorlauf`, `WMZ_Ruecklauf`, `WMZ_ok` (bool), `Kalibrierfaktor`.
- `HeatpumpSPS/doc/Grfana-queries.txt`: Flux-Beispiele Tages-/Monats-COP aus Zählerdifferenzen.

**Fertig wenn:** Nutzer hat auf dem Pi gebaut (`ninja -C build`), Service neu gestartet, neue Felder in `journalctl -u heatpump -f` sichtbar.

## Schritt 8 – Hardware & Inbetriebnahme (Nutzer)

Vor Bestellung prüfen: Sharky-Fühler (Pt500, direkt eintauchend, M10×1) passt in vorhandenen Kugelhahn; 230 V am Einbauort für Modul-Netzteil.
Stückliste: Sharky 775 qp 2,5 / 130 mm / G1B / Rücklauf / Pt500 (✔ bestellt 2026-12-10: 3057150, gebraucht; Batterietyp bei Lieferung prüfen) + Modbus-RTU-Modul (Diehl 3071008/3071093); 2 Flachdichtungen G1; ggf. D-Zelle; SELV-Netzteil 12–24 V am Einbauort (≤ 1 m) + 100-mA-Sicherung; Waveshare RS485 TO ETH (B); verdrilltes Kabel (z. B. J-Y(St)Y 2×2×0,8); 2× 120 Ω.
Konfiguration: Modul Slave-ID statisch 1 (Holding 1000 = 0x0001), Update-Periode 600 (D-Zelle) bzw. 1800 (A-Zelle); Gateway feste IP 192.168.178.15, Modus Modbus TCP↔RTU, 9600 8N1. Danach Verifikation unten.

## Verifikation (Gesamt)

1. Manuals: jede PDF lesbar, Modell im Text bestätigt.
2. Build in XAE fehlerfrei (Nutzer); vorher XML/GUIDs/plcproj gegen bestehende Dateien geprüft.
3. S0: nach Abgleich 24 h PLC-Zählerstand vs. DRT428DC-Display (≤ 0,01 kWh Abweichung); P_el im RUNNING 2–3,3 kW.
4. Modbus vom PC: `modpoll -m tcp -a 1 -r 1 -c 32 -t 3:float -f 192.168.178.15` (oder `mbpoll … -B -1`) → Werte = Sharky-Display (Korrektur aus Schritt 2: `-f` für Big-Endian-Floats, `-c` zählt Floats).
5. SPS-Werte vs. Sharky-Display (Energie, Durchfluss, Temperaturen); Live-P_th vs. Register „Leistung“; COP 3,3–5,4.
6. Fehlerfall: Gateway abziehen → nach 180 s `meterOk` FALSE, Log-Eintrag, COP „–“, Zustandsmaschine unbeeinflusst.
7. Tageswechsel → `copToday` neu.
8. HMI und Grafana zeigen die Werte.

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
- **P_el-Anzeigeschwelle:** Wegen des 60-s-Timeouts aus Schritt 3 erscheint P_el < 30 W als 0. Die Energie zählt trotzdem.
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
