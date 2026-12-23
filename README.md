# BY-HOBBY — DIY Circuit Diagrams

Clean, consistent, open-licensed circuit schematics accompanying DIY electronics demo videos on the **BY-HOBBY** YouTube channel.

> [!CAUTION]
> **High-Voltage Safety Warning**
> Two circuits in this repository ([1.5V–9V to High-Voltage Step-Up Inverter](1_5To220V.jpg) and [Mini Flyback High-Voltage Driver](tesla_coil_ckt.png)) produce **dangerous high voltages (hundreds of volts to 5–10 kV)**. High voltage can cause severe electric shock, burns, or fire. These diagrams are provided **strictly for educational reference**—do not build or test them unless you understand high-voltage safety, insulation, and safe discharge procedures.

---

## Circuit Index

All existing root-level image filenames (`.png` / `.jpg`) are kept unchanged so links in published YouTube video descriptions continue to work. Editable vector source files are stored in [`schematics/`](schematics/).

| Circuit | Image (Video Link) | Editable SVG | Supply | Safety / Notes | YouTube Video |
| --- | --- | --- | --- | --- | --- |
| **1.5V–9V to High-Voltage Step-Up Inverter** | [1_5To220V.jpg](1_5To220V.jpg) | [1_5To220V.svg](schematics/1_5To220V.svg) | 1.5V–9V DC | ⚠️ **HIGH VOLTAGE** | _[Add link]_ |
| **2-LED Astable Multivibrator (Flasher)** | [Astable-Multivibrator-2LED.png](Astable-Multivibrator-2LED.png) | [Astable-Multivibrator-2LED.svg](schematics/Astable-Multivibrator-2LED.svg) | 3.7V DC | Beginner friendly | _[Add link]_ |
| **EMF / Static Field Detector ("Ghost Detector")** | [ghost_detector.png](ghost_detector.png) | [ghost_detector.svg](schematics/ghost_detector.svg) | 6V DC | Beginner friendly | _[Add link]_ |
| **7-LED Cascade Voltage Indicator** | [LED_VOLTMETER.png](LED_VOLTMETER.png) | [LED_VOLTMETER.svg](schematics/LED_VOLTMETER.svg) | ~10V DC input | Beginner friendly | _[Add link]_ |
| **NE555 Timer — Astable Multivibrator** | [NE555Astable.png](NE555Astable.png) | [NE555Astable.svg](schematics/NE555Astable.svg) | 5V–15V DC | Reference schematic | _[Add link]_ |
| **Simple Soil Moisture Indicator** | [Soil_Moisture.png](Soil_Moisture.png) | [Soil_Moisture.svg](schematics/Soil_Moisture.svg) | 3.3V DC | Beginner friendly | _[Add link]_ |
| **Mini Flyback High-Voltage Driver ("Tesla Coil")** | [tesla_coil_ckt.png](tesla_coil_ckt.png) | [tesla_coil_ckt.svg](schematics/tesla_coil_ckt.svg) | 12V DC | ⚠️ **EXTREME HV (5–10 kV)** | _[Add link]_ |
| **Simple Darlington Touch Sensor** | [Touch_Sensor.png](Touch_Sensor.png) | [Touch_Sensor.svg](schematics/Touch_Sensor.svg) | 5V–9V DC | Beginner friendly | _[Add link]_ |

---

## Bill of Materials (BOM) & Build Notes

### 1. 1.5V–9V to High-Voltage Step-Up Inverter ⚠️
![1.5V–9V to High-Voltage Step-Up Inverter](1_5To220V.jpg)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| R1 | Resistor | 27 kΩ (1/4 W) | 1 | _[Optional tolerance/note]_ |
| C1 | Capacitor | 0.1 µF (100 nF) | 1 | Ceramic or film |
| Q1 | Transistor (NPN) | 2N2222 | 1 | Verify pinout (E-B-C) |
| Q2 | Transistor (PNP) | 2N2907 | 1 | Verify pinout (E-B-C) |
| T1 | Step-down transformer (used reversed) | 220 V : 6.3 V | 1 | Low-V (6.3 V) winding = primary; 220 V winding = HV output |

> ⚠️ **Safety:** Never touch the secondary output terminals while powered. Test with insulated leads and appropriate current limiting.

---

### 2. 2-LED Astable Multivibrator (Flasher)
![2-LED Astable Multivibrator](Astable-Multivibrator-2LED.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| R1, R4 | Resistor | 147 Ω (or 150 Ω–330 Ω) | 2 | 147 Ω was used in the demo; standard 150 Ω–330 Ω works well |
| R2, R3 | Resistor | 47 kΩ | 2 | Controls blink rate with C1/C2 |
| C1, C2 | Electrolytic capacitor | 10 µF (≥ 10 V) | 2 | Mind polarity (`+` faces LED/collector side) |
| L1, L2 | LED | 3 mm or 5 mm | 2 | _[Color used in video]_ |
| Q1, Q2 | Transistor (NPN) | BC547 / 2N2222 | 2 | Any general-purpose NPN works |
| — | Power source | 3.7 V DC (e.g., 18650 cell) | 1 | _[Add battery holder link if desired]_ |

---

### 3. EMF / Static Field Detector ("Ghost Detector")
![EMF / Static Field Detector](ghost_detector.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| R1 | Resistor | 1 MΩ | 1 | _[1/4 W]_ |
| R2 | Resistor | 100 kΩ | 1 | _[1/4 W]_ |
| R3 | Resistor | 220 Ω | 1 | Current-limiting resistor for LED1 |
| Q1, Q2, Q3 | Transistor (NPN) | BC547 | 3 | Cascaded high-gain amplifier |
| LED1 | LED | 3 mm or 5 mm | 1 | Indicator LED |
| ANT | Wire antenna | 10–20 cm insulated copper wire | 1 | Keep clear of AC mains wiring |
| — | Power source | 6 V DC | 1 | e.g., 4 × AA battery pack |

_Note: This is a fun static/EMF pickup demo—not a scientific instrument. Earlier diagram typo `"Anteena"` has been corrected to `"Antenna"`._

---

### 4. 7-LED Cascade Voltage Indicator
![7-LED Cascade Voltage Indicator](LED_VOLTMETER.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| D1–D7 | LED | Red (or matching color) | 7 | ~1.8–2.0 V forward drop each (approx. indicator ladder) |
| R1–R7 | Resistor | 1 kΩ (1/4 W) | 7 | Pull-down / shunt resistors |
| Vs1 | Input voltage under test | ~0–10 V DC | 1 | More LEDs light as input voltage increases |

---

### 5. NE555 Timer — Astable Multivibrator
![NE555 Timer Astable Multivibrator](NE555Astable.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| U1 | Timer IC | NE555 | 1 | Supply: 5 V–15 V DC |
| R1, R2 | Resistor | _[Choose for target frequency]_ | 2 | Typical: 1 kΩ–100 kΩ |
| C | Capacitor | _[Choose for target frequency]_ | 1 | Typical: 10 nF–100 µF |
| C1 | Capacitor | 10 nF | 1 | Control pin (pin 5) bypass capacitor |

Approximate oscillation frequency:

```text
f ≈ 1.44 / ((R1 + 2 × R2) × C)
```

---

### 6. Simple Soil Moisture Indicator
![Simple Soil Moisture Indicator](Soil_Moisture.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| R1 | Resistor | 220 kΩ (1/4 W) | 1 | Bias resistor for Q1 |
| LED1 | LED | Red (3 mm) | 1 | _[Add series resistor if using > 3.3 V]_ |
| Q1 | Transistor (NPN) | BC547 | 1 | — |
| — | Soil probes | 2 conductive nails / copper strips | 1 pair | Insert into soil spaced a few cm apart |
| — | Power source | 3.3 V DC | 1 | — |

_Behavior: Dry soil leaves Q1 biased ON via R1 so the LED glows; wet soil conducts Q1's base toward GND so Q1 turns OFF and the LED dims/extinguishes._

---

### 7. Mini Flyback High-Voltage Driver ("Tesla Coil") ⚠️
![Mini Flyback High-Voltage Driver](tesla_coil_ckt.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| U1 | Module | NE555 Pulse Generator Module | 1 | Adjustable frequency/duty cycle |
| R1 | Resistor | 22 kΩ (1/4 W) | 1 | Feedback / bias resistor |
| Q1 | Transistor (NPN) | 2N2222 | 1 | Check heat dissipation & ratings for your supply |
| Q2 | Transistor (NPN) | BC547 | 1 | Driver stage from U1 output |
| T1 | Flyback transformer | Salvaged CRT TV EHT flyback Tx | 1 | Pinout varies by model—verify windings before powering |
| — | Power source | 12 V DC | 1 | Current-limited supply recommended |

> ⚠️ **Safety:** Output is **5–10 kV** and can cause severe shock, burns, RF interference, or fire. Keep away from pacemakers, electronics, and flammable materials. Verify flyback winding pinout independently before connecting.

---

### 8. Simple Darlington Touch Sensor
![Simple Darlington Touch Sensor](Touch_Sensor.png)

| Ref | Component | Value / Part | Qty | Notes |
| --- | --- | --- | --- | --- |
| R1 | Resistor | 100 kΩ (1/4 W) | 1 | Collector load for Q1 |
| R2 | Resistor | 150 Ω (use 330 Ω for 9 V) | 1 | Current-limiting resistor for LED1 |
| Q1, Q2 | Transistor (NPN) | BC547 | 2 | Darlington-style high-gain pair |
| LED1 | LED | 3 mm or 5 mm | 1 | Lights when touching both contacts |
| — | Touch pads | Exposed copper wires / pads | 1 pair | Touch simultaneously with a finger |
| — | Power source | 5 V–9 V DC | 1 | Adjust R2 based on supply voltage |

---

## Disclaimer & Attribution

* These circuits are **classic, well-known educational electronics topologies** (not original inventions of BY-HOBBY). They are shared solely for **DIY learning and video demonstrations**.
* Every SVG schematic in [`schematics/`](schematics/) and every exported PNG/JPG image in this repository has been **redrawn from scratch** with original layout, symbols, and styling so the image files themselves are cleanly owned and freely shareable.
* **No warranty:** Circuit values and pinouts should always be verified against component datasheets before building. Build and test at your own risk, especially for high-voltage projects.

### Sources / Credits (if adapted from a specific reference)

| Circuit | Original Inspiration / Reference |
| --- | --- |
| 1.5V–9V to HV Step-Up | Classic complementary BJT blocking/step-up oscillator _[Add URL if known]_ |
| 2-LED Astable Multivibrator | Standard textbook 2-transistor astable multivibrator |
| EMF / Static Field Detector | Common 3-BC547 hobby EMF detector _[Add URL if known]_ |
| 7-LED Cascade Voltage Indicator | Simple series diode/resistor ladder demo |
| NE555 Astable | Standard NE555 datasheet astable configuration |
| Soil Moisture Indicator | Classic single-NPN conductivity indicator |
| Mini Flyback HV Driver | Community NE555 + flyback HV demo _[Add URL if known]_ |
| Darlington Touch Sensor | Standard dual-NPN Darlington touch switch |

*(If you are the original author of a specific non-standard variant shown in a video and would like explicit credit or a link added, please open an issue or pull request.)*

---

## Repository Layout

```text
.
├── README.md
├── LICENSE
├── schematics/                 # Editable, original vector SVG source files
│   ├── 1_5To220V.svg
│   ├── Astable-Multivibrator-2LED.svg
│   ├── ghost_detector.svg
│   ├── LED_VOLTMETER.svg
│   ├── NE555Astable.svg
│   ├── Soil_Moisture.svg
│   ├── tesla_coil_ckt.svg
│   └── Touch_Sensor.svg
└── *.png / *.jpg               # High-res 2× exports (filenames kept for YouTube links)
```

---

## License

The redrawn schematic files (`schematics/*.svg`), exported images (`*.png`, `*.jpg`), and documentation in this repository are licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)** — see [LICENSE](LICENSE).

You are free to share and adapt these diagrams (including for videos, blogs, and classes) as long as you give appropriate credit to **BY-HOBBY** (`https://github.com/BY-HOBBY/Circuits`).
