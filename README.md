# 🖨️ Home Assistant Blueprints – 3D-Drucker

Willkommen in meinem Repository für Home Assistant Blueprints rund um das Thema 3D-Druck und Smart Home.

---

## 💡 3D-Drucker Licht aus & Benachrichtigung nach Druckende

Dieser Blueprint schaltet die Beleuchtung deines 3D-Druckers automatisch aus und sendet auf Wunsch eine Push-Benachrichtigung an dein Smartphone, sobald ein Druck abgeschlossen ist.

### ⚡ Direkt-Import in Home Assistant

Klicke auf den Button, um den Blueprint direkt in deine Home Assistant Instanz zu importieren:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://home-assistant.io)](https://home-assistant.io)

### ✨ Funktionen & Konfiguration
* **Schutz vor Fehlalarmen:** Reagiert gezielt auf den Statuswechsel (z. B. von *running* auf *finish*) und nutzt eine einstellbare Wartezeit, um Fehlauslösungen nach Neustarts zu verhindern.
* **Optionale Benachrichtigung:** Sendet auf Wunsch eine Push-Mitteilung über die Home Assistant Companion App.
* **Kompatibilität:** Universell einsetzbar für Bambu Lab, OctoPrint, Moonraker/Klipper oder Prusa (für LEDs und smarte Steckdosen).

### ✨ Funktionen
* **Schutz vor Fehlalarmen:** Löst nur aus, wenn der Drucker tatsächlich vom Status *Druckt* auf *Fertig* wechselt – nicht bei Verbindungsabbrüchen oder HA-Neustarts.
* **Intelligente Wartezeit:** Wartet eine einstellbare Zeit im Zustand *Fertig* ab. Startet innerhalb dieser Zeit ein neuer Druck, wird der Vorgang sauber abgebrochen.
* **Optionale Push-Benachrichtigung:** Informiert dich auf Wunsch direkt über die Home Assistant Companion App, wenn dein Druck bereit zur Entnahme ist.
* **Universell einsetzbar:** Kompatibel mit Bambu Lab (z. B. P1S, X1C, A1), OctoPrint, Moonraker/Klipper oder Prusa. Unterstützt sowohl integrierte LEDs (`light`) als auch smarte Steckdosen (`switch`).

### ⚙️ Konfiguration
Nach dem Import stehen dir folgende Einstellungsmöglichkeiten zur Verfügung:

| Option | Beschreibung | Standard / Beispiel |
| :--- | :--- | :--- |
| **Drucker-Status Sensor** | Der Sensor, der den aktuellen Druckstatus meldet. | `sensor.p1s_..._druckstatus` |
| **Status-Text für „Druckt“** | Vorheriger Status vor Druckende *(Groß-/Kleinschreibung beachten!)*. | `running` (oder `printing`) |
| **Status-Text für „Fertig“** | Ziel-Status bei abgeschlossenem Druck. | `finish` (oder `finished`, `complete`) |
| **Wartezeit nach Druckende** | Zeitspanne, die der Status *Fertig* anliegen muss, bevor das Licht ausgeht. | `00:00:30` (30 Sekunden) |
| **Drucker-Licht** | Die Licht- oder Schalter-Entität für die Beleuchtung. | `light.p1s_..._druckraumbeleuchtung` |
| **Handy-Benachrichtigung senden?** | Schaltet die Push-Benachrichtigung ein oder aus. | Aus (`false`) |
| **Smartphone für Benachrichtigung** | Dein mobiles Gerät mit installierter Home Assistant App. | *(Optional)* |
| **Titel & Text der Nachricht** | Individueller Text für deine Push-Mitteilung. | Titel: `3D-Drucker`, Text: `Der Druck ist fertig!` |

---

## 🛠️ Manueller Import
Falls der Import-Button nicht funktioniert:
1. Öffne in Home Assistant **Einstellungen -> Automatisierungen & Szenen -> Vorlagen (Blueprints)**.
2. Klicke unten rechts auf **Blueprint importieren**.
3. Füge die URL der `.yaml`-Datei aus diesem Repository ein und klicke auf **Vorschau**.
