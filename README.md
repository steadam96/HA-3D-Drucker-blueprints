# 🖨️ Home Assistant Blueprints – 3D-Drucker

Willkommen in meinem Repository für Home Assistant Blueprints! Hier findest du nützliche Automatisierungs-Vorlagen rund um das Thema 3D-Druck und Smart Home.

---

## 💡 3D-Drucker Licht nach Druck ausschalten

Dieser Blueprint schaltet die Beleuchtung deines 3D-Druckers automatisch aus, sobald ein Druckvorgang abgeschlossen ist. Optional lässt sich eine Verzögerung einstellen, damit das fertige Bauteil noch kurz beleuchtet bleibt oder Zeitraffer-Aufnahmen sauber beendet werden können.

### ⚡ Direkt-Import in Home Assistant

Klicke auf den Button, um den Blueprint direkt in deine Home Assistant Instanz zu importieren:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://home-assistant.io)](https://home-assistant.io)

### ✨ Funktionen
* **Universell einsetzbar:** Kompatibel mit gängigen Integrationen wie Bambu Lab, OctoPrint, Moonraker/Klipper oder Prusa.
* **Flexible Lichtsteuerung:** Unterstützt sowohl integrierte Drucker-LEDs (`light`) als auch nachgerüstete LED-Streifen an smarten Steckdosen (`switch`).
* **Einstellbare Verzögerung:** Wartezeit nach Druckende frei wählbar (Standard: 2 Minuten).

### ⚙️ Konfiguration
Nach dem Import müssen folgende Felder ausgefüllt werden:

| Option | Beschreibung | Beispiel |
| :--- | :--- | :--- |
| **Drucker-Status Sensor** | Der Sensor, der den aktuellen Druckstatus meldet. | `sensor.p1s_print_status` |
| **Status-Text für „Fertig“** | Der exakte Zustand des Sensors bei Druckende *(Groß-/Kleinschreibung beachten!)*. | `finish`, `finished` oder `complete` |
| **Drucker-Licht** | Die Licht- oder Schalter-Entität für die Beleuchtung. | `light.drucker_kammerlicht` |
| **Verzögerung** | Wartezeit, bevor das Licht ausgeschaltet wird. | `00:02:00` (2 Minuten) |

---

## 🛠️ Manueller Import
Falls der Import-Button nicht funktioniert:
1. Öffne in Home Assistant **Einstellungen -> Automatisierungen & Szenen -> Vorlagen (Blueprints)**.
2. Klicke unten rechts auf **Blueprint importieren**.
3. Füge die URL der `.yaml`-Datei aus diesem Repository ein und klicke auf **Vorschau**.
