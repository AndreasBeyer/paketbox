# Paketbox Steuerung 📦

![Tests](https://github.com/lechmax/paketbox/workflows/Paketbox%20Tests/badge.svg)

![Paketbox](blueprint/Paketbox.jpeg)
*Die intelligente Paketbox mit automatischer Lieferannahme und Verriegelung.*

Dieses Projekt steuert eine intelligente Paketbox mit einem **Raspberry Pi Zero W2**. Die Box kann Pakete sicher aufnehmen, automatisch verriegeln und entleeren. Die Steuerung erfolgt über zwei Elektormotoren und diverse Sensoren mit professioneller Fehlerbehandlung und Logging. Sensorein- und Motorausgänge sind galvanisch über Optokoppler vom Raspberry Pi getrennt.

## So funktioniert die Paketbox

Was passiert, wenn der nächste Paketbote kommt, bevor jemand die erste Lieferung abgeholt hat? Zwei bewegliche Bodenklappen trennen die Ablage von den Paketen darunter. Über eine separate Tür lässt sich das untere Fach leeren.

![Drei Phasen im Schnitt. Das Paket liegt auf zwei Klappen, fällt beim Öffnen ins untere Fach und bleibt nach dem Schließen dort.](blueprint/funktionszeichnung/Paketbox-Heft.png)

[Heftgrafik als PDF](blueprint/funktionszeichnung/Paketbox-Heft.pdf) · [Bearbeitbare SVG](blueprint/funktionszeichnung/Paketbox-Heft.svg?raw=true) · [Illustrierte A4-Übersicht](blueprint/funktionszeichnung/Paketbox-Funktionszeichnung.pdf) · [Alle Grafiken und Druckhinweise](blueprint/funktionszeichnung/)

> **Quetschgefahr.** Die Grafik zeigt den Normalbetrieb. Die Klappen können auch bei offener Tür anlaufen. [Hinweise zur Verriegelung und zur Lichtschranke](#-verriegelung-und-sicherheit)

## ✨ Features
- **Automatisches Öffnen und Schließen** der Entleerungsklappen
- **Automatische Türverriegelung** nach dem Schließen der Zustellertür
- **Umfassende Sensorüberwachung** für alle Klappen und Türen
- **Robuste Fehlerbehandlung** mit automatischen ERROR-States
- **Professionelles Logging** mit Datei- und Console-Output
- **Mock-Modus** für lokale Entwicklung ohne Hardware
- **MQTT-Integration** für IoT-Benachrichtigungen
- **Thread-sichere Zustandsverwaltung** mit Locking-Mechanismen
- **Modulare Architektur** mit separaten Komponenten
- **15-Minuten-Watchdog** für geöffnete Paketzustellertüren inkl. MQTT-Warnung und Auto-Entleerung
- **Lichtschranke** zur Prüfung vor und am Ende der Schließfahrt
- **MQTT-basierte Steuerung** (Status, Zusteller/Briefkasten/Entleerung, Auto-Lock-Door)
- **Zeitgesteuerte Türverriegelung** mit konfigurierbaren Sperrzeiten
- **Ereignisse für Briefkasten & Paketbox** über MQTT Entleerungsbetrieb

## 🆕 Neueste Änderungen (Frühjahr 2026)
- **Watchdog für die Zustellertür** – Bleibt die Tür 15 Minuten offen, versucht die Steuerung, eine MQTT-Warnung zu senden und die Bodenklappen bei offener Tür zu öffnen.
- **Zentraler TimerManager** – `TimerManager.py` koordiniert Motor-, Prüf- und Watchdog-Timer. Schlägt das Abschalten der Relais fehl, bleiben die Abschalttimer aktiv.
- **Verbesserter Fehler-Reset**: `ResetErrorState()` initialisiert Türsensoren neu, setzt Motorzustände sicher auf `STOPPED` und verhindert doppelte MQTT-Fehlerbenachrichtigungen.

### Korrektur: schnelles Öffnen und Schließen der Zustellertür
Motorzyklen und Timer-Callbacks werden gemeinsam synchronisiert. Abgebrochene oder ersetzte Timer dürfen weder Relais noch Zustände eines neueren Zyklus verändern. Wiederholte Türkontakte starten während einer laufenden Klappenfahrt keinen zusätzlichen Entleerungszyklus.

Wird die Zustellertür während der Öffnungsfahrt geöffnet, wird die Öffnungsfahrt samt Endlagenprüfung abgebrochen, bevor die Klappen schließen. Bereits laufendes Schließen wird nicht neu gestartet; die Tür wird erst nach erfolgreicher Schließprüfung entriegelt. Echte Endlagenfehler lösen weiterhin den Fehlerzustand aus und erfordern einen manuellen Reset. Die Wartezeit im Log entspricht jetzt `Config.CLOSURE_DELAY` (standardmäßig 60 Sekunden).

Schlägt die Freigabe eines Motorrelais fehl, wird keine Gegenfahrt gestartet. Alle Motorrelais werden freizugeben versucht, vorhandene Abschalttimer bleiben aktiv und die Freigabe wird wiederholt. Der Fehler bleibt bis zum manuellen Reset bestehen; solange eine Freigabe fehlschlägt, wird der Reset verweigert. Bei anhaltendem Hardwarefehler die Motorversorgung sicher abschalten und die Anlage prüfen: Software kann eine physische Abschaltung nicht garantieren.

## 🔧 Hardware

### 🏗️ Bauweise und Konstruktion

#### Korpus und Verkleidung
- **Skelett**: 22mm Sekieferplatten für Stabilität und Witterungsbeständigkeit
- **Dachabdichtung**: Wetterfeste Untersparrenbahn zum Schutz vor Feuchte
- **Außenverkleidung**: Lärchenbretter für natürlichen, langlebigen Wetterschutz und ästhetisches Erscheinungsbild

#### Dach
- **Hauptelement**: Edelstahlwanne mit zwei Überläufen für sichere Wasserableitung
- **Wassermanagement**: Dränage- und Wasserspeicherelement mit Filtervlies
- **Begrünung**: Sedum-Dachbegrünung für Isolierung, Regenwasserbewirtschaftung und Ästhetik

![Paketbox Draufsicht](blueprint/Paketbox_Draufsicht.jpg)
*Draufsicht der Paketbox zeigt die räumliche Anordnung der Paketzustellungsklappe, Briefkastenklappe und Mülltonnentür.*

### 🚪 Türen und Klappen

Die Paketbox verfügt über mehrere spezialisierte Öffnungen:

#### 1. **Paketzustellungsklappe**
1. Von der Straße aus legt der Zusteller das Paket auf die beiden Bodenklappen. Ein Seilzug mit Feder und Gegengewicht schließt die Zustellertür.
2. Beim Schließen startet der Türkontakt die Wartezeit, auch wenn das Fach leer ist. Bleibt die Tür geschlossen, steuert der Raspberry Pi nach 60 Sekunden den Magnetbolzen an. Die Wartezeit lässt sich in `config.py` ändern.
3. Zwei Linearantriebe schwenken die Bodenklappen nach unten. Das Paket fällt ins untere Fach.
4. Die Klappen schließen wieder, wenn beide die offene Endlage erreicht haben und die Lichtschranke kein Hindernis meldet. Erst wenn die Schließprüfung für beide Klappen „geschlossen“ ergibt, gibt die Steuerung die Zustellertür wieder frei.

#### 2. **Briefkastenklappe**
- Zum Entnehmen von Briefen aus dem integrierten Briefkasten
- Mit Magnetschalter ausgestattet

#### 3. **Mülltonnentür**
- Separate Tür zur sicheren Unterbringung der Mülltonne
- Mit Magnetschalter ausgestattet

### 🔐 Verriegelung und Sicherheit

> **Quetschgefahr.** Nach 15 Minuten können die Bodenklappen auch bei offener Zustellertür anlaufen. Nicht in den Bewegungsbereich greifen. Vor Arbeiten an der Mechanik die Motorversorgung abschalten und gegen Wiedereinschalten sichern.

#### Magnetbolzen-System
Im Normalbetrieb soll der Magnetbolzen die Zustellertür während der Klappenfahrt verriegeln. Die Software prüft vor dem Öffnen der Bodenklappen nicht separat, ob der Bolzen tatsächlich eingerastet ist.

#### Lichtschranke
Die Lichtschranke sitzt unterhalb der Bodenklappen. Meldet sie dort ein Hindernis, startet die Schließfahrt nicht. **Die Software garantiert keinen Sofortstopp während der Fahrt.**

### 📡 Sensorik und Steuerung

#### Magnetkontaktsensoren
- In **allen Türen und Klappen** eingebaut
- Erkennen Öffnen und Schließen der einzelnen Komponenten
- Liefern Rückmeldung für sichere Zustandsverfolgung

#### Endlagensensoren
- An beiden **Linearmotor-Klappen** für Position (offen/geschlossen)
- Ermöglichen sichere Koordination des Öffnungs- und Schließvorgangs

#### Steuerelektronik
- **Raspberry Pi Zero W2** als zentrale Steuereinheit mit GPIO-Kontrolle
- **Galvanische Trennung**: Sensorein- und Motorausgänge sind über Optokoppler galvanisch vom Raspberry Pi getrennt
  - Schützt die empfindliche Elektronik des Raspberry Pi vor Spannungsspitzen und Störungen
  - Erhöht die Zuverlässigkeit und Lebensdauer der Steuerung
  - Ermöglicht sichere Arbeit mit unterschiedlichen Spannungssystemen
- **Relais-Board** für Motorsteuerung und Magnetbolzen-Verriegelung
- **2 Linearmotoren** mit präziser Positionskontrolle für Entleerungsklappen

### 💡 Beleuchtung

- **Automatische Beleuchtung** in den Fächern für Mülltonne und Pakete
- Wird durch Magnetschalter bei Türöffnung ein- und ausgeschaltet
- Verbessert Benutzerfreundlichkeit und Sicherheit

![Elektronische Komponenten der Paketbox](blueprint/electronic_components.jpg)
*Elektronische Komponenten: Raspberry Pi, Relais-Board, Sensorleitungen und Spannungsversorgung.*

## 🚀 Quick Start

### Installation
1. **Python 3** installieren (3.7+)
2. **Repository klonen**:
   ```bash
   git clone https://github.com/lechmax/paketbox.git
   cd paketbox
   ```
3. **Abhängigkeiten** (optional):
   ```bash
   pip install paho-mqtt  # Für MQTT-Funktionalität
   pip install RPi.GPIO   # Nur auf Raspberry Pi
   ```

### Erste Schritte
```bash
# Lokaler Test (Mock-Modus)
python paketbox.py

# Tests ausführen (empfohlen)
python tests/run_tests.py

```

## 🛠️ Entwicklung & Test

### Lokale Entwicklung
```bash
# Mock-Modus für Entwicklung ohne Hardware
python paketbox.py
# Ausgabe: "[MOCK] GPIO setmode(BCM)" zeigt Simulation an

# Tests ausführen (umfassend)
python tests/run_tests.py

# Spezifische Tests
python -m unittest tests.test_paketbox.TestPaketBox.test_Klappen_oeffnen_success -v
```

### Test-Umgebung
Das Projekt enthält eine umfassende Test-Suite:
- **GPIO-Simulation**: Vollständige Hardware-Simulation ohne Raspberry Pi
- **Unit Tests**: Testen einzelne Komponenten und Funktionen
- **Integration Tests**: Testen komplette Arbeitsabläufe
- **Thread-Safety Tests**: Prüfen gleichzeitige Operationen

```bash
# Alle Tests ausführen (dauert ~1-2 Minuten)
PYTHONPATH=. python tests/run_tests.py

# Einzelne Test-Klasse
PYTHONPATH=. python -m unittest tests.test_paketbox.TestPaketBox -v
```

### Logging & Debugging
```bash
# Log-Datei überwachen
tail -f paketbox.log

# Debug-Level erhöhen (in paketbox.py)
logging.basicConfig(level=logging.DEBUG)
```

### Code-Qualität
- **GPIO-Debouncing**: Verhindert Mehrfachauslösung von Sensoren
- **Thread-Safe**: Alle Zustandsänderungen sind thread-sicher implementiert
- **Error Recovery**: Automatische ERROR-States bei Hardware-Fehlern
- **Zentrale Konfiguration**: Alle Parameter in `config.py`
- **Timer-Management**: Sichere Verwaltung von Motor-Timern

## 📁 Projektstruktur

```
max_paket_box/
├── paketbox.py                     # Hauptsteuerung (Version 0.7.0)
├── handler.py                      # Handler-Funktionen für GPIO und Motoren
├── state.py                        # Zentrale Zustandsverwaltung
├── config.py                       # Konfiguration und GPIO-Pin-Zuordnungen
├── PaketBoxState.py                # Zustandsklassen (Door/Motor States)
├── TimerManager.py                 # Timer-Verwaltung für Motoren
├── mqtt.py                         # MQTT-Integration für IoT-Benachrichtigungen
├── blueprint/
│   ├── funktionszeichnung/         # Heftgrafik, Schnittansicht und A4-Übersicht
│   ├── electronic_components.jpg   # Aufbau Schaltschrank mit Raspberry Pi
│   ├── Paketbox Seitenansicht.jpg  # Technische Zeichnung Korpus Seitenasicht
│   ├── Paketbox_Draufsicht.jpg     # Technische Zeichnung Korpus Draufsicht
│   └── Paketbox.jpeg               # Ansicht fertige Paketbox
├── tests/
│   ├── test_paketbox.py            # Umfassende Unit Tests
│   └── run_tests.py                # Test Runner mit detailliertem Output
├── paketbox.log                    # Strukturierte Log-Datei
└── README.md                       # Diese Datei
```

### Modulare Architektur (Version 0.8.0)
Das System wurde in separate Module aufgeteilt:
- **`paketbox.py`**: Hauptsteuerung und GPIO-Event-Loop
- **`handler.py`**: GPIO-Handler und Motor-Steuerungsfunktionen
- **`state.py`**: Zentrale Zustandsverwaltung für Thread-Sicherheit
- **`config.py`**: Alle Konfigurationen und GPIO-Pin-Zuordnungen
- **`PaketBoxState.py`**: Enum-Definitionen für Tür- und Motorstatus
- **`TimerManager.py`**: Sichere Verwaltung von Motor-Timern
- **`mqtt.py`**: MQTT-Integration mit Fallback-Mechanismus

## ⚙️ Konfiguration (config.py)

Die `config.py` enthält alle Systemparameter und GPIO-Pin-Zuordnungen:

### Timer & Steuerung
```python
CLOSURE_DELAY = 60              # Wartezeit ab Türschluss bis zum Öffnen der Bodenklappen (Sekunden)
CLOSURE_TIMER_SECONDS = 65      # Zeit zum automatischen Schließen der Klappen
OPENING_TIMER_SECONDS = 65      # Zeit zum automatischen Öffnen der Klappen
DEBOUNCE_TIME = 0.2             # Entprellungszeit für Sensoren (Sekunden)
```

### Türverriegelung
```python
TIME_LOCK_DOOR = "00:00"        # Uhrzeit: Türverriegelung aktiviert
TIME_UNLOCK_DOOR = "05:30"      # Uhrzeit: Türverriegelung deaktiviert (Lieferung möglich)
```

**Setup**: `python setup_versioning.py`
**Dokumentation**: Siehe `VERSIONING.md`

## 🌐 MQTT-Integration

Das System unterstützt MQTT für IoT-Benachrichtigungen:

```bash
# MQTT-Konfiguration über Umgebungsvariablen
export MQTT_BROKER="your-mqtt-broker.local"
export MQTT_USER="username"
export MQTT_PASS="password"

# Oder Standard-Fallback-Werte verwenden (für Tests)
python paketbox.py  # Verwendet Fallback-Werte wenn MQTT nicht verfügbar
```

**MQTT-Topics**:
- `home/raspi/paketbox_text` - Statusnachrichten
- `home/raspi/paketbox` - Paket-Zusteller-Events
- `home/raspi/briefkasten` - Briefkasten-Events
- `home/raspi/paketboxleeren` - Paketbox-Entleerungs-Events

## ⚠️ Sicherheit & Fehlerbehandlung

### Auswertung der Lichtschranke
`paketbox.py` fragt die Eingänge etwa einmal pro Sekunde ab. Kurze Unterbrechungen können unbemerkt bleiben. `handler.py` prüft den gespeicherten Zustand vor dem Schließen und bei der abschließenden Endlagenprüfung. Meldet die Lichtschranke bei einer dieser Prüfungen ein Hindernis, wechselt die Steuerung in den Fehlerzustand. Eine Unterbrechung während der Fahrt löst keinen unmittelbaren Motorstopp aus.

### Automatische Fehlererkennung
Erreicht eine Klappe bei der Prüfung die erwartete Endlage nicht, meldet die Steuerung einen Fehler. Nach einem solchen Fehler oder einem Nothalt ist ein manueller Reset erforderlich. Vorher die Ursache beheben und den Bewegungsbereich freihalten.

### Reset-Funktionen
```python
# Manueller Reset bei Fehlerzuständen
handler.ResetErrorState()  # Prüft die Relaisfreigabe nach Abschaltfehlern und liest die Türzustände neu ein
handler.ResetDoors()       # Kann eine Schließfahrt auslösen
```

## 🧪 Test-Coverage

Die Test-Suite deckt ab:
- ✅ Alle GPIO-Event-Handler (Klappen, Türen, Sensoren)
- ✅ Alle Motor-Steuerungsfunktionen (Öffnen/Schließen mit Timern)
- ✅ Tür-Verriegelung/Entriegelung
- ✅ Komplette Lieferzyklen (End-to-End)
- ✅ Fehlererkennung und Wiederherstellung
- ✅ Thread-sichere Zustandsverwaltung
- ✅ GPIO-Debouncing und Timer-Operationen
- ✅ MQTT-Integration (mit Fallback)
- ✅ Motor-Blockage-Szenarien

### Validierung
```bash
# Kritische Validierung nach Änderungen
python tests/run_tests.py  # Alle Tests müssen bestehen
python paketbox.py         # Anwendung muss ohne Fehler starten
```

## 📊 System-Requirements

### Laufzeit-Abhängigkeiten
- **Python 3.7+**: Hauptsprache
- **Standard-Bibliotheken**: threading, logging, time, enum
- **Optional**: paho-mqtt (für MQTT-Funktionalität)
- **Hardware**: RPi.GPIO (nur auf Raspberry Pi)

### Entwicklungs-Abhängigkeiten  
- **unittest**: Für Tests (integriert)
- **unittest.mock**: Für Hardware-Mocking (integriert)
- **Keine externen Tools**: Vollständig in Python implementiert

## Lizenz
MIT

## Autoren
- Andreas Beyer
- Maximilian Lechner
