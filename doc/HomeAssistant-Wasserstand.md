# Wasserstand der Quelle aus Home Assistant

Die SPS bekommt den Wasserstand der Quelle von Home Assistant
(`sensor.spring_flow_sensor_eth_wasserhoehe`, http://192.168.178.104:8123/).
Home Assistant **schreibt** den Wert per ADS in die SPS-Variable `GVL.waterLevelFromHA` (INT, in **1/10 cm**, z.B. `824` = 82.4 cm).
INT statt REAL, weil der HA-Dienst `ads.write_data_by_name` den Wert immer in eine Ganzzahl umwandelt (`Coerce(int)`).
Ein REAL würde die Nachkommastelle verlieren.
Dafür ist keine zusätzliche Beckhoff-Lizenz nötig.

## Funktionsweise in der SPS

- `FB_Processdata` übernimmt jeden Wert ≥ 0 aus `GVL.waterLevelFromHA` (geteilt durch 10) nach `pd.sensor.waterLevel` [cm]
  und setzt `GVL.waterLevelFromHA` wieder auf `-1`. So wird jede Übertragung erkannt, auch wenn der Wert gleich bleibt.
- Kommt **2 Minuten** lang kein neuer Wert, wird `pd.sensor.waterLevelValid = FALSE`.
  Nach einem SPS-Neustart ist der Wert ungültig, bis der erste Wert eintrifft.
- **Ist der Wert ungültig, wird der Wasserstand ignoriert.** Die Wärmepumpe arbeitet dann nach der bisherigen Logik.
  Im Dashboard wird der Wasserstand grau angezeigt (Warnung `WaterTankDataMissing`).

| Einstellung (HMI)       | Variable                              | Bereich        | Default | Wirkung                                              |
|-------------------------|---------------------------------------|----------------|---------|------------------------------------------------------|
| min. Wasserpegel Start  | `GVL.configValues.waterLevelStartMin` | 40.0 – 110.0 cm | 80 cm   | WP darf nur starten, wenn der Pegel **darüber** liegt |
| min. Wasserpegel Stopp  | `GVL.configValues.waterLevelStopMin`  | 30.0 – 110.0 cm | 55 cm   | WP stoppt, wenn der Pegel **darunter** fällt          |

Ist der Start-Wert kleiner eingestellt als der Stopp-Wert, gilt der Stopp-Wert auch als Startschwelle.
So wird ständiges Ein- und Ausschalten verhindert.
Ein Stopp wegen Wasserstand läuft wie ein normales Ausschalten ab: Abkühlen, danach gilt die Mindest-Ausschaltdauer.

## Einrichtung

### 1. ADS-Route auf dem CX5110 für Home Assistant anlegen

Die ADS-Bibliothek in Home Assistant (pyads) meldet sich mit der AmsNetId `<HA-IP>.1.1` an,
also `192.168.178.104.1.1`.

In TwinCAT XAE: Zielsystem `CX-7CCAE0` → **SYSTEM → Routes → Static Routes → Add**:
- Route Name: `HomeAssistant`
- AmsNetId: `192.168.178.104.1.1`
- Address: `192.168.178.104`
- Transport: TCP/IP

Alternativ den Eintrag in `\TwinCAT\3.1\Target\StaticRoutes.xml` auf dem CX ergänzen und TwinCAT neu starten.

**Wichtig:** Die Route muss unter **Statische Routes** stehen. Steht sie nur unter *Aktuelle Routes*, ist sie temporär und nach einem Neustart des CX weg.
Die AmsNetId der Route muss genau der AmsNetId entsprechen, mit der sich Home Assistant meldet. Läuft HA in Docker ohne `network_mode: host`,
kommt die Verbindung von einer anderen IP und die Route passt nicht.

### 2. ADS-Integration in Home Assistant (`configuration.yaml`)

```yaml
ads:
  device: 5.124.202.224.1.1       # z.B. 5.124.202.224.1.1 - siehe TwinCAT: SYSTEM -> Routes bzw. CX Device Manager
  port: 851                       # PLC-Laufzeit 1
  ip_address: 192.168.178.14
```

Danach Home Assistant neu starten.

### 3. Automation in Home Assistant

```yaml
alias: "Wärmepumpe: Wasserstand an SPS senden"
mode: queued
max: 5
triggers:
  - trigger: state
    entity_id: sensor.spring_flow_sensor_eth_wasserhoehe
  - trigger: time_pattern
    seconds: "/30"              # zyklisch senden - die SPS erwartet spätestens alle 2 Minuten einen Wert
conditions:
  # nur gültige Zahlen senden; bei 'unavailable'/'unknown' wird nichts gesendet -> SPS-Watchdog läuft ab
  - condition: template
    value_template: "{{ is_number(states('sensor.spring_flow_sensor_eth_wasserhoehe')) }}"
actions:
  - action: ads.write_data_by_name
    data:
      adsvar: GVL.waterLevelFromHA
      adstype: int
      value: "{{ (states('sensor.spring_flow_sensor_eth_wasserhoehe') | float * 10) | round(0) | int }}"   # in 1/10 cm
```

**Wichtig:** Die SPS erwartet den Wert in **cm**. Liefert der Sensor eine andere Einheit (z.B. m),
muss der Wert im Template umgerechnet werden (bei Metern z.B. `* 1000` statt `* 10`).

### 4. Test

1. Dienst in HA manuell testen: **Entwicklerwerkzeuge → Aktionen** → `ads.write_data_by_name` mit
   `adsvar: GVL.waterLevelFromHA`, `adstype: int`, `value: 777` ausführen.
   Danach muss `MAIN.pd.sensor.waterLevel` in TwinCAT 77.7 zeigen.
   Fehler stehen unter **Einstellungen → System → Protokolle** (nach `ads` filtern).
2. `MAIN.pd.sensor.waterLevel` zeigt den Wasserstand, `MAIN.pd.sensor.waterLevelValid` = TRUE.
3. Automation in HA deaktivieren: Nach 2 Minuten wird `waterLevelValid` = FALSE und der Wert im Dashboard grau.
