# Anleitung: Ventilposition manuell einstellen (Carel EVD evolution, EVD0000)

Diese Anleitung beschreibt, wie das elektronische Expansionsventil über das Display des
Carel-Treibers **EVD evolution** manuell auf eine feste Öffnung (Beispiel: **80 %**) gestellt wird.

Quelle: `EVD_serie.pdf` (Handbuch „EVD evolution“ +0300005DE, rel. 3.4)
– Kap. 3.2 „Display und Tasten“, Kap. 3.4 „Programmiermodus“, Kap. 6.5 „Manuelle Positionierung“,
Parametertabelle 8.a.

---

## 1. Grundlagen

Die manuelle Positionierung erfolgt über zwei Parameter der **Service-Ebene** (Passwort **22**):

| Parameter                    | Default | Min | Max  | Einheit | Bedeutung                              |
|------------------------------|---------|-----|------|---------|----------------------------------------|
| `Aktiv. man. Ventilposition` | 0       | 0   | 1    | –       | 0 = Regelbetrieb, 1 = manuelle Position |
| `Man. Ventilposition`        | 0       | 0   | 9999 | Stufe   | Zielposition des Ventils in Schritten  |

Die Position wird **in Stufen (Schritten)** angegeben, **nicht in Prozent**.

### Umrechnung Prozent → Stufen

```
Stufen = Öffnung[%] / 100 × Hö.reg.stufen EEV
```

Für ein CAREL-ExV-Ventil beträgt `Hö.reg.stufen EEV` standardmäßig **480 Stufen**:

| Öffnung | Stufen (bei 480) |
|---------|------------------|
| 25 %    | 120              |
| 50 %    | 240              |
| 80 %    | **384**          |
| 100 %   | 480              |

> **Prüfen:** Der tatsächliche Wert von `Hö.reg.stufen EEV` ist im **Hersteller-Menü**
> (Passwort **66** → Kategorie **„Ventil“**) einsehbar. Weicht er von 480 ab, damit rechnen.

---

## 2. Tasten

| Taste       | Funktion                                                             |
|-------------|----------------------------------------------------------------------|
| **Prg**     | Fenster zur Passworteingabe öffnen                                   |
| **Esc**     | Programmiermodus verlassen / Änderung verwerfen / zurück             |
| **UP/DOWN** | Parameter wählen bzw. Wert erhöhen/vermindern                        |
| **Enter**   | In die Wertänderung wechseln / Wert bzw. Ziffer bestätigen           |

---

## 3. Schritt-für-Schritt: Ventil auf 80 % stellen

### A) Service-Ebene öffnen

1. **Esc** ein- oder mehrmals drücken, bis die Standardanzeige erscheint.
2. **Prg** drücken → Fenster für die Passworteingabe erscheint.
3. **Enter** drücken → der Cursor steht auf der **rechten Ziffer**.
4. Mit **UP/DOWN** die **2** einstellen → **Enter** (Cursor springt eine Ziffer nach links).
5. Mit **UP/DOWN** die **2** einstellen → **Enter**.
   *(Passwort = 22; die Ziffern werden von rechts nach links eingegeben.)*
6. Bei richtigem Passwort erscheint der erste Parameter **„Netzwerkadresse“**.
   Die Service-Ebene ist eine fortlaufende Liste (keine Kategorien).

### B) Zielposition eintragen (zuerst!)

7. Mit **UP/DOWN** bis zum Parameter **„Man. Ventilposition“** blättern.
8. **Enter** drücken → Wertänderung.
9. Mit **UP/DOWN** den Wert **384** einstellen → **Enter** zum Bestätigen.

### C) Manuelle Positionierung aktivieren

10. Mit **UP/DOWN** zum Parameter **„Aktiv. man. Ventilposition“** wechseln.
11. **Enter** → mit **UP/DOWN** auf **1** stellen → **Enter**.
12. **Esc** drücken, um den Programmiermodus zu verlassen.

> **Warum diese Reihenfolge?** Das Ventil fährt sofort nach dem Aktivieren auf den Wert von
> `Man. Ventilposition`. Ist dieser noch 0 (Default), würde das Ventil zuerst komplett schließen
> und erst nach der Eingabe von 384 wieder öffnen.

### D) Kontrolle

- In der Standardanzeige mit **UP/DOWN** blättern → **„Ventilöffnung“** in % sollte ca. **80 %** zeigen.
- Während der Bewegung leuchtet die LED **OPEN** (bzw. **CLOSE** beim Schließen).

---

## 4. Zurück in den Regelbetrieb

1. **Esc** → **Prg** → Passwort **22** eingeben (wie oben).
2. Zu **„Aktiv. man. Ventilposition“** blättern → **Enter** → **0** → **Enter**.
3. **Esc** zum Verlassen.

Der Treiber übernimmt wieder die Überhitzungsregelung.

---

## 5. Wichtige Hinweise

- ⚠️ **Keine Schutzfunktionen im manuellen Betrieb:** Die Regelung ist im Wartezustand.
  Alarme bleiben aktiv, aber Überhitzungsregelung sowie die Schutzfunktionen **LowSH, LOP, MOP**
  greifen **nicht** ein. Die manuelle Positionierung hat Vorrang vor allen Zuständen/Schutzfunktionen.
  Bei laufendem Verdichter und großer Öffnung (80 %) besteht die Gefahr von
  **Flüssigkeitsschlägen** – Überhitzung dabei beobachten!
- **Nicht remanent:** Nach einem Stromausfall/Neustart ist die manuelle Positionierung
  **nicht** mehr aktiv; der Treiber regelt wieder normal.
- **Netzwerkbetrieb:** Bei Kommunikationsfehler (LAN error) kann die manuelle Positionierung
  vorübergehend gesperrt sein (Parameter „Stopp manuelle Positionierung bei Netzfehler“).
- **Timeout:** Wird 5 Minuten lang keine Taste gedrückt, kehrt das Display zur Standardanzeige
  zurück – nicht bestätigte Änderungen gehen verloren.
- Werte außerhalb des zulässigen Bereichs werden nicht übernommen; der Parameter springt auf
  den vorherigen Wert zurück.
- Die manuelle Positionierung kann jederzeit aktiviert werden – im **Stand-by** oder während
  der **Regelung**.

---

## 6. Kurzfassung

```
Esc … → Prg → Enter → [2] Enter → [2] Enter        (Passwort 22, rechte Ziffer zuerst)
UP/DOWN → "Man. Ventilposition"        → Enter → 384 → Enter
UP/DOWN → "Aktiv. man. Ventilposition" → Enter → 1   → Enter
Esc
Zurück:  "Aktiv. man. Ventilposition" → 0
```
