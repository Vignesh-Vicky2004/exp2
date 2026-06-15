# 🔬 Complete Guide: Laser Driver Circuit Experiment

## Objective
Design and build a **Voltage-Controlled Current Source (VCCS)** using an LM358 Op-Amp and BC547 NPN transistor to safely drive a Laser Diode with controlled constant current, commanded by an ESP32 DAC output.

---

## 1. Theory Summary (Quick Recap)

The circuit is a **closed-loop analog current regulator**:

1. The ESP32 DAC outputs a control voltage $V_{in}$ (0–3.3 V)
2. A voltage divider ($R_1$, $R_2$) scales $V_{in}$ down to a tiny reference voltage at the Op-Amp's non-inverting input (IN+)
3. The Op-Amp drives the BC547 transistor base via $R_3$
4. The load current flows: **VCC → Laser Diode → BC547 (collector→emitter) → $R_{sense}$ → GND**
5. The voltage across $R_{sense}$ feeds back to the Op-Amp's inverting input (IN−)
6. The Op-Amp continuously adjusts the transistor drive until $V_{IN-} = V_{IN+}$, locking the current to a precise value

### Key Transfer Function

$$I_o = \frac{R_2}{R_{sense} \times (R_1 + R_2)} \times V_{in}$$

With the design values this simplifies to:

$$\boxed{I_o \approx 0.1 \times V_{in}}$$

> That is: **100 mA of load current per 1 V of input voltage**.

---

## 2. Complete Component List

| Component | Symbol | Value | Standard Value to Use | Notes |
|-----------|--------|-------|----------------------|-------|
| Sense Resistor | $R_{sense}$ | 100 mΩ | **0.1 Ω** (1/2 W or 1 W) | Current sense; use a dedicated low-ohm resistor |
| Input Divider (top) | $R_1$ | 39.6 kΩ | **39 kΩ** (E24 standard) | Or use 33 kΩ + 6.8 kΩ in series for precision |
| Input Divider (bottom) | $R_2$ | 400 Ω | **390 Ω** (E24 standard) | Connects IN+ to GND |
| Isolation Resistor | $R_3$ | 153 Ω | **150 Ω** (E24 standard) | Between Op-Amp output and BJT base |
| Feedback Resistor | $R_4$ | 10–100 kΩ | **47 kΩ** (recommended) | Stability; from emitter node to IN− |
| Compensation Cap | $C_1$ | 100 nF–1 µF | **100 nF** ceramic | Between Op-Amp output and IN− |
| Op-Amp | U1 | LM358 | LM358 | Dual op-amp, use one channel |
| NPN Transistor | Q1 | BC547 | BC547 | $I_{C(max)} = 100$ mA |
| Laser Diode | LD | — | Your specific LD | **Check its max current rating!** |
| Microcontroller | — | ESP32 | ESP32 DevKit | DAC on GPIO25 or GPIO26 |

### Additional Items Needed
- **Breadboard** (full-size recommended)
- **5V DC Power Supply** (bench supply or regulated adapter) — for VCC
- **USB cable** for ESP32 (also powers ESP32)
- **Multimeter** (at least 2 recommended — one for voltage, one for current)
- **Jumper wires** (male-to-male)
- **Safety goggles** ⚠️ (MANDATORY when laser is active)

> [!CAUTION]
> **Know your Laser Diode's maximum current rating before starting!**
> - Typical red pointer laser diode: **20–30 mA max**
> - Higher-power laser diodes: **100–500 mA**
> - The BC547 transistor limits you to **100 mA maximum** regardless
> - **Never exceed your laser diode's rated current — it will be permanently destroyed instantly!**

---

## 3. Design Calculations (Step-by-Step)

### Step 1: Determine the Transfer Function

The voltage divider creates:

$$V_{IN+} = V_{in} \times \frac{R_2}{R_1 + R_2}$$

The Op-Amp forces $V_{IN-} = V_{IN+}$ (virtual short), and $V_{IN-} = V_{sense} = I_o \times R_{sense}$

Therefore:

$$I_o \times R_{sense} = V_{in} \times \frac{R_2}{R_1 + R_2}$$

$$\boxed{I_o = \frac{R_2}{R_{sense} \times (R_1 + R_2)} \times V_{in}}$$

### Step 2: Plug in Values

Using standard component values ($R_1 = 39\text{ k}\Omega$, $R_2 = 390\text{ }\Omega$, $R_{sense} = 0.1\text{ }\Omega$):

$$I_o = \frac{390}{0.1 \times (39000 + 390)} \times V_{in} = \frac{390}{3939} \times V_{in}$$

$$\boxed{I_o = 0.09901 \times V_{in} \approx 0.099 \text{ A/V} \approx 99 \text{ mA per Volt}}$$

### Step 3: Calculate Voltage Divider Ratio

$$\frac{R_2}{R_1 + R_2} = \frac{390}{39390} = 0.00990 \approx \frac{1}{101}$$

So: $V_{IN+} \approx V_{in} / 101$

### Step 4: Verify Compliance Voltage

The supply voltage must satisfy:

$$V_{CC} > V_{f(\text{laser})} + V_{CE(sat)} + V_{sense}$$

| Parameter | Typical Value |
|-----------|--------------|
| $V_{f(\text{laser})}$ (red laser diode) | 2.0–2.5 V |
| $V_{CE(sat)}$ (BC547) | 0.2–0.6 V |
| $V_{sense}$ (at 100 mA) | 10 mV |
| **Minimum VCC needed** | **~3.2 V** |
| **Recommended VCC** | **5.0 V** ✅ |

> [!IMPORTANT]
> Use **5V DC** for VCC. This gives adequate headroom for the laser forward voltage, transistor saturation, and sense resistor drop.

### Step 5: Verify LM358 Compatibility

| Parameter | Value | OK? |
|-----------|-------|-----|
| Supply voltage (single supply) | 5V | ✅ (3V–32V range) |
| Input common-mode range | 0V to V+ − 1.5V = 3.5V | ✅ (ESP32 DAC: 0–3.3V) |
| Output swing low | ~20 mV above GND | ✅ (can turn off BJT) |
| Output swing high | V+ − 1.5V = 3.5V | ✅ (only need ~1V to drive BJT) |
| Input offset voltage | 2–7 mV | ⚠️ See note below |

> [!WARNING]
> The LM358's input offset voltage (up to 7 mV) is significant compared to $V_{IN+}$ at low currents. For example, at $I_o = 30$ mA, $V_{IN+} = 3$ mV, so a 5 mV offset could cause a large error. **Expect inaccuracy at very low currents (below ~30 mA).** The linearity improves at higher currents.

---

## 4. Circuit Wiring — Detailed Breadboard Instructions

### Pin Configuration Reference

**LM358 Pinout (8-pin DIP):**
```
         ┌───┐
 OUT_A  1│   │8  V+  (VCC = 5V)
  IN−A  2│   │7  OUT_B (unused)
  IN+A  3│   │6  IN−B  (unused)
   V−   4│   │5  IN+B  (unused)
         └───┘
```
We use **Channel A** (pins 1, 2, 3). Pin 4 = GND, Pin 8 = VCC.

**BC547 Pinout (flat side facing you, legs down):**
```
  E  B  C
  │  │  │
  (flat side)
```
- **E** = Emitter (left)
- **B** = Base (center)
- **C** = Collector (right)

> [!CAUTION]
> Verify your specific BC547 package with its datasheet! Some manufacturers may differ.

### Step-by-Step Wiring

> [!NOTE]
> **Keep ALL power supplies OFF during wiring!**

#### Step 1: Place Components on Breadboard
- Place the **LM358** IC straddling the center gap
- Place the **BC547** transistor nearby (not on the IC)
- Place all resistors and capacitor

#### Step 2: Power the LM358
| LM358 Pin | Connect To |
|-----------|-----------|
| Pin 8 (V+) | **+5V rail** (VCC) |
| Pin 4 (V−) | **GND rail** |

#### Step 3: Build the Input Voltage Divider (to IN+)
```
ESP32 GPIO25 ──── [R1 = 39 kΩ] ──── Node A ──── [R2 = 390 Ω] ──── GND
                                        │
                                   LM358 Pin 3 (IN+)
```
- Connect one end of **R1 (39 kΩ)** to the ESP32 **GPIO25** (DAC output)
- Connect the other end of R1 to the other end of **R2 (390 Ω)** — this junction is **Node A**
- Connect the other end of R2 to **GND**
- Connect **Node A** to **LM358 Pin 3 (IN+)**

#### Step 4: Connect the Op-Amp Output to BJT Base
```
LM358 Pin 1 (OUT) ──── [R3 = 150 Ω] ──── BC547 Base
```
- Connect **R3 (150 Ω)** from LM358 Pin 1 to BC547 Base (center pin)

#### Step 5: Connect the Load Path
```
+5V (VCC) ──── [LASER DIODE (+) to (−)] ──── BC547 Collector
```
- Laser diode **anode (+)** connects to **+5V rail**
- Laser diode **cathode (−)** connects to **BC547 Collector** (right pin)

#### Step 6: Connect the Sense Resistor
```
BC547 Emitter ──── Node B ──── [R_sense = 0.1 Ω] ──── GND
```
- Connect **BC547 Emitter** (left pin) to one end of **$R_{sense}$ (0.1 Ω)**
- Connect the other end of $R_{sense}$ to **GND**
- **Node B** is the junction of Emitter and $R_{sense}$ (top of $R_{sense}$)

#### Step 7: Connect Feedback to IN−
```
Node B (Emitter / top of R_sense) ──── [R4 = 47 kΩ] ──── LM358 Pin 2 (IN−)
```
- Connect **R4 (47 kΩ)** from **Node B** to **LM358 Pin 2 (IN−)**

#### Step 8: Connect Compensation Capacitor
```
LM358 Pin 1 (OUT) ──── [C1 = 100 nF] ──── LM358 Pin 2 (IN−)
```
- Connect **C1 (100 nF)** from **LM358 Pin 1 (OUT)** to **LM358 Pin 2 (IN−)**

#### Step 9: Connect Grounds Together
- **ESP32 GND** → Breadboard **GND rail**
- **5V Supply GND** → Breadboard **GND rail**
- All grounds **MUST** be common!

### Complete Wiring Summary Diagram

```
                              +5V (VCC)
                                │
                           ┌────┤
                           │LASER│
                           │DIODE│
                           └────┤
                                │
                           Collector
ESP32                      ┌───┴───┐
GPIO25 ──[R1=39kΩ]──┐     │ BC547 │
                     ├──IN+│       │
            [R2=390Ω]│     │       │
                     │     └───┬───┘
                    GND    Emitter  Base
                                │      │
                          Node B│  [R3=150Ω]
                                │      │
    ┌──[R4=47kΩ]────────────────┤   LM358
    │                           │   Pin 1 (OUT)
    │  ┌──[C1=100nF]───────────────────┤
    │  │                        │
    ├──┴── LM358 Pin 2 (IN−)   │
    │                     [R_sense=0.1Ω]
    │                           │
    │                          GND
    │
    └── (same Node B)
```

---

## 5. ESP32 Arduino Code

Upload this code to the ESP32 using Arduino IDE:

### Prerequisites
- Install **ESP32 board package** in Arduino IDE
- Select board: **ESP32 Dev Module**
- Select correct COM port

### Code

```cpp
/*
 * Laser Driver VCCS Control - ESP32 DAC
 * 
 * Circuit: LM358 + BC547 + R_sense = 0.1Ω
 * Transfer function: I_o ≈ 0.099 × V_in (A)
 * DAC: GPIO25 (8-bit, 0-3.3V)
 * 
 * SAFETY: BC547 max = 100 mA → Do NOT set DAC above 78!
 *         Check YOUR laser diode max current first!
 */

const int DAC_PIN = 25;           // GPIO25 = DAC Channel 1
const float R_SENSE = 0.1;        // Sense resistor (Ω)
const float R1 = 39000.0;         // Input divider top (Ω)
const float R2 = 390.0;           // Input divider bottom (Ω)
const float DAC_MAX_V = 3.3;      // ESP32 DAC reference voltage
const int DAC_MAX = 255;          // 8-bit resolution
const int SAFE_DAC_MAX = 78;      // Limits current to ~100 mA

void setup() {
  Serial.begin(115200);
  dacWrite(DAC_PIN, 0);           // Start at 0V for SAFETY
  delay(1000);
  
  Serial.println("========================================");
  Serial.println("  LASER DRIVER VCCS - ESP32 Controller  ");
  Serial.println("========================================");
  Serial.println();
  Serial.println("Commands:");
  Serial.println("  <number>  - Set DAC value (0-255)");
  Serial.println("  s         - Auto sweep (0 to safe max)");
  Serial.println("  r         - Reset DAC to 0");
  Serial.println();
  Serial.printf("Safe DAC max: %d (≈100 mA for BC547)\n", SAFE_DAC_MAX);
  Serial.println("========================================");
}

float dacToVin(int dacVal) {
  return (float)dacVal * DAC_MAX_V / DAC_MAX;
}

float vinToVinPlus(float vin) {
  return vin * R2 / (R1 + R2);
}

float vinPlusToIo(float vinPlus) {
  return vinPlus / R_SENSE;
}

void printReadings(int dacVal) {
  float vin = dacToVin(dacVal);
  float vinPlus = vinToVinPlus(vin);
  float io = vinPlusToIo(vinPlus);
  
  Serial.printf("DAC=%3d | Vin=%5.3fV | VIN+=%6.2fmV | Expected Io=%6.1fmA\n",
                dacVal, vin, vinPlus * 1000.0, io * 1000.0);
}

void loop() {
  if (Serial.available()) {
    String input = Serial.readStringUntil('\n');
    input.trim();
    
    if (input.equalsIgnoreCase("s")) {
      // === AUTO SWEEP MODE ===
      Serial.println("\n--- AUTO SWEEP ---");
      Serial.println("DAC | Vin(V)  | VIN+(mV) | Expected Io(mA)");
      Serial.println("----|---------|----------|----------------");
      
      for (int dac = 0; dac <= SAFE_DAC_MAX; dac += 5) {
        dacWrite(DAC_PIN, dac);
        delay(500);  // Let circuit stabilize
        printReadings(dac);
        delay(1500); // Time to take measurements
      }
      
      dacWrite(DAC_PIN, 0);  // Safety: return to 0
      Serial.println("\n>>> Sweep complete. DAC reset to 0.");
      Serial.println(">>> Record your multimeter readings and compare!\n");
      
    } else if (input.equalsIgnoreCase("r")) {
      // === RESET ===
      dacWrite(DAC_PIN, 0);
      Serial.println(">>> DAC reset to 0. Laser OFF.");
      
    } else {
      // === MANUAL SET ===
      int dacVal = input.toInt();
      
      if (dacVal < 0 || dacVal > DAC_MAX) {
        Serial.println("ERROR: DAC value must be 0-255");
        return;
      }
      
      if (dacVal > SAFE_DAC_MAX) {
        Serial.printf("⚠ WARNING: DAC=%d exceeds safe limit (%d)!\n", 
                       dacVal, SAFE_DAC_MAX);
        Serial.println("  This may exceed BC547's 100 mA limit.");
        Serial.println("  Proceeding anyway...");
      }
      
      dacWrite(DAC_PIN, dacVal);
      printReadings(dacVal);
    }
  }
}
```

### How to Use
1. Upload the code to ESP32
2. Open **Serial Monitor** at **115200 baud**
3. Type `r` and press Enter → resets to 0 (laser OFF)
4. Type a number (e.g., `10`) and press Enter → sets that DAC value
5. Type `s` and press Enter → runs automatic sweep from 0 to safe max
6. At each step, measure with your multimeter and record in your table

---

## 6. Complete Expected Results Table

### Calculated Values (Using $R_1 = 39\text{ k}\Omega$, $R_2 = 390\text{ }\Omega$, $R_{sense} = 0.1\text{ }\Omega$)

The formulas:
- $V_{in} = \text{DAC} \times \frac{3.3}{255}$
- $V_{IN+} = V_{in} \times \frac{390}{39390}$
- $V_{sense} = V_{IN+}$ (Op-Amp virtual short)
- $V_{IN-} = V_{sense}$ (same node via $R_4$)
- $I_o = \frac{V_{sense}}{R_{sense}} = \frac{V_{sense}}{0.1}$

| DAC Value | $V_{in}$ (V) | $V_{IN+}$ (mV) | $V_{IN-}$ (mV) | $V_{sense}$ (mV) | $I_o$ (mA) |
|:---------:|:------------:|:---------------:|:---------------:|:-----------------:|:-----------:|
| 0         | 0.000        | 0.00            | 0.00            | 0.00              | **0.0**     |
| 5         | 0.065        | 0.64            | ≈0.64           | 0.64              | **6.4**     |
| 10        | 0.129        | 1.28            | ≈1.28           | 1.28              | **12.8**    |
| 15        | 0.194        | 1.92            | ≈1.92           | 1.92              | **19.2**    |
| 20        | 0.259        | 2.57            | ≈2.57           | 2.57              | **25.7**    |
| 25        | 0.324        | 3.21            | ≈3.21           | 3.21              | **32.1**    |
| 30        | 0.388        | 3.85            | ≈3.85           | 3.85              | **38.5**    |
| 35        | 0.453        | 4.49            | ≈4.49           | 4.49              | **44.9**    |
| 40        | 0.518        | 5.13            | ≈5.13           | 5.13              | **51.3**    |
| 45        | 0.582        | 5.77            | ≈5.77           | 5.77              | **57.7**    |
| 50        | 0.647        | 6.41            | ≈6.41           | 6.41              | **64.1**    |
| 55        | 0.712        | 7.06            | ≈7.06           | 7.06              | **70.6**    |
| 60        | 0.776        | 7.70            | ≈7.70           | 7.70              | **77.0**    |
| 65        | 0.841        | 8.34            | ≈8.34           | 8.34              | **83.4**    |
| 70        | 0.906        | 8.98            | ≈8.98           | 8.98              | **89.7**    |
| 75        | 0.971        | 9.62            | ≈9.62           | 9.62              | **96.2**    |
| 78        | 1.009        | 10.00           | ≈10.00          | 10.00             | **100.0** ⚠️ |

> [!WARNING]
> **Do NOT exceed DAC = 78** (100 mA) — this is the BC547's maximum collector current!
> If your laser diode is rated for less (e.g., 25 mA), stop at DAC ≈ 20.

### What Your Graph Should Look Like

When you plot $I_o$ (y-axis) vs $V_{in}$ (x-axis), you should see:
- A **straight line** passing through the origin
- **Slope** ≈ 99 mA/V (or equivalently 0.099 A/V)
- **Minor deviations** at very low currents (< 20 mA) due to LM358 offset voltage
- The line should **flatten/saturate** if you exceed the compliance voltage limit

```
I_o (mA)
  100 ┤                                    ●
      │                                 ●
   80 ┤                              ●
      │                           ●
   60 ┤                        ●
      │                     ●
   40 ┤                  ●
      │               ●
   20 ┤            ●
      │        ●
    0 ┤─●──────────────────────────────────── V_in (V)
      0.0   0.2   0.4   0.6   0.8   1.0
```

---

## 7. Step-by-Step Experiment Procedure

### Phase 1: Pre-Assembly Checks ✅

- [ ] Identify all components and verify values with a multimeter
- [ ] Measure actual resistance of $R_1$, $R_2$, $R_{sense}$ (record these — you'll use them for precise calculations)
- [ ] Identify BC547 pin configuration (E-B-C) using the datasheet
- [ ] Identify LM358 pin configuration
- [ ] Identify laser diode polarity (anode/cathode)
- [ ] **Determine your laser diode's maximum current rating**
- [ ] Ensure all power supplies are **OFF**

### Phase 2: Build the Circuit

1. **Place LM358** on breadboard (straddling center gap)
2. **Wire LM358 power**: Pin 8 → +5V, Pin 4 → GND
3. **Build voltage divider**: $R_1$ from ESP32 GPIO25 to LM358 Pin 3, $R_2$ from LM358 Pin 3 to GND
4. **Place BC547** on breadboard
5. **Connect Op-Amp output to base**: $R_3$ from LM358 Pin 1 to BC547 Base
6. **Connect load path**: +5V → Laser Diode → BC547 Collector
7. **Connect sense resistor**: BC547 Emitter → $R_{sense}$ → GND
8. **Connect feedback**: $R_4$ from BC547 Emitter (top of $R_{sense}$) to LM358 Pin 2 (IN−)
9. **Connect compensation**: $C_1$ from LM358 Pin 1 to LM358 Pin 2
10. **Connect grounds**: ESP32 GND and 5V supply GND to the same breadboard GND rail

### Phase 3: Verification Before Power-On

> [!CAUTION]
> **Double-check EVERYTHING before applying power. A wiring mistake can instantly destroy the laser diode.**

- [ ] Verify +5V and GND connections to LM358 are correct (not reversed!)
- [ ] Verify laser diode polarity (anode to +5V, cathode to collector)
- [ ] Verify BC547 E-B-C connections match the schematic
- [ ] Verify no short circuits on the breadboard
- [ ] ESP32 DAC is set to **0** (upload the code first)
- [ ] Put on **safety goggles** 🥽

### Phase 4: Power-On and Testing

1. **Upload** the ESP32 code → it initializes DAC to 0V
2. **Open Serial Monitor** at 115200 baud
3. **Turn ON the 5V supply** — the laser should be OFF (no current)
4. Type `10` → sets DAC to 10 → expect ~12.8 mA
5. **Measure with multimeter:**
   - $V_{in}$: Measure voltage at ESP32 GPIO25 with respect to GND
   - $V_{IN+}$: Measure voltage at LM358 Pin 3 with respect to GND
   - $V_{IN-}$: Measure voltage at LM358 Pin 2 with respect to GND
   - $V_{sense}$: Measure voltage across $R_{sense}$ (between BC547 emitter and GND)
   - $I_o$: Calculate as $V_{sense} / R_{sense}$, or measure directly with ammeter in series
6. **Record values** in your observation table
7. **Increase DAC** in steps (e.g., 5, 10, 15, 20, ... up to your safe limit)
8. Or type `s` to run the **automatic sweep**

### Phase 5: Data Collection

Fill in this observation table during the experiment:

| DAC | $V_{in}$ (V) | $V_{IN+}$ (mV) | $V_{IN-}$ (mV) | $V_{sense}$ (mV) | $I_o$ (mA) [Calculated] | $I_o$ (mA) [Measured] |
|:---:|:------------:|:---------------:|:---------------:|:-----------------:|:------------------------:|:----------------------:|
| 0   |              |                 |                 |                   |                          |                        |
| 10  |              |                 |                 |                   |                          |                        |
| 20  |              |                 |                 |                   |                          |                        |
| 30  |              |                 |                 |                   |                          |                        |
| 40  |              |                 |                 |                   |                          |                        |
| 50  |              |                 |                 |                   |                          |                        |
| 60  |              |                 |                 |                   |                          |                        |
| 70  |              |                 |                 |                   |                          |                        |
| 78  |              |                 |                 |                   |                          |                        |

> **Calculated** $I_o$ = $V_{sense(\text{measured})} / R_{sense}$
> **Measured** $I_o$ = Ammeter reading (if using ammeter in series)

---

## 8. Calculations to Verify During the Experiment

### Verification 1: Virtual Short
Check that $V_{IN-} \approx V_{IN+}$ for each measurement point.

- They should match within **±5-10 mV** (due to LM358 offset)
- If they differ by much more, check your wiring

### Verification 2: Load Current
Calculate load current from the sense voltage:

$$I_o = \frac{V_{sense}}{R_{sense}} = \frac{V_{sense}}{0.1\text{ }\Omega}$$

For example, if you measure $V_{sense} = 5.1$ mV:

$$I_o = \frac{5.1 \text{ mV}}{0.1 \text{ Ω}} = \frac{0.0051}{0.1} = 0.051 \text{ A} = 51 \text{ mA}$$

### Verification 3: Linearity
The ratio $I_o / V_{in}$ should be approximately constant (~99 mA/V) across all measurement points.

### Verification 4: Divider Ratio
Check that $V_{IN+} / V_{in} \approx 0.0099$ (approximately 1/101).

---

## 9. Common Problems & Troubleshooting

| Problem | Possible Cause | Solution |
|---------|---------------|----------|
| Laser doesn't turn on at all | Wrong laser polarity | Swap anode/cathode |
| | BC547 E-B-C swapped | Verify pinout with datasheet |
| | LM358 power reversed | Check Pin 4=GND, Pin 8=+5V |
| | $R_3$ or base connection broken | Check continuity |
| Current doesn't change with DAC | Voltage divider wired wrong | Verify $R_1$, $R_2$ connections |
| | IN+ and IN− swapped | Swap Pin 2 and Pin 3 connections |
| | DAC pin wrong | Verify GPIO25 is being used |
| Current much higher than expected | $R_{sense}$ wrong value | Verify with multimeter |
| | Op-Amp oscillating | Increase $C_1$ to 1 µF |
| | $R_4$ missing | Add feedback resistor |
| Laser flickers or circuit oscillates | Missing compensation | Add/increase $C_1$ |
| | $R_3$ too small or missing | Add 150 Ω at base |
| | Long wires acting as antenna | Shorten connections |
| $V_{IN-}$ doesn't match $V_{IN+}$ | LM358 saturated | Check supply voltage is adequate |
| | Large input offset | Normal for LM358 at low currents |
| Readings noisy / inconsistent | Breadboard contact issues | Press components firmly, clean contacts |
| | Power supply noise | Add 100 µF capacitor across VCC-GND |
| Laser destroyed 💀 | Current exceeded max rating | Laser must be replaced. Lower $V_{in}$ range. |

---

## 10. Safety Reminders

> [!CAUTION]
> 1. **ALWAYS wear safety goggles** when the laser is powered
> 2. **NEVER look directly into the laser beam** or its reflection
> 3. **ALWAYS start with DAC = 0** and increase slowly
> 4. **NEVER exceed your laser diode's maximum current rating**
> 5. **Turn OFF power before changing wiring**
> 6. **Keep the laser beam pointed at a non-reflective surface**

---

## 11. Sample Viva / Theory Questions & Answers

**Q1: Why must a laser diode be driven with constant current, not constant voltage?**
> Because the laser diode has a very steep exponential I-V curve. A tiny change in voltage causes a massive change in current, which can destroy the diode. A VCCS automatically adjusts voltage to maintain constant current regardless of temperature or voltage variations.

**Q2: What is the role of $R_{sense}$?**
> $R_{sense}$ converts the load current into a proportional voltage ($V_{sense} = I_o \times R_{sense}$) that serves as feedback to the Op-Amp, enabling closed-loop current regulation.

**Q3: Why is $R_{sense}$ so small (0.1 Ω)?**
> To minimize power dissipation and voltage drop across the sense resistor, maximizing the voltage available for the laser diode (compliance voltage). $P_{R_{sense}} = I_o^2 \times R_{sense} = (0.1)^2 \times 0.1 = 1$ mW at 100 mA.

**Q4: What is compliance voltage?**
> The maximum voltage the driver can deliver to the load while maintaining current regulation. $V_{compliance} = V_{CC} - V_{CE(sat)} - V_{sense}$. If the load requires more voltage, the current drops below the set value.

**Q5: What is the purpose of $R_3$, $R_4$, and $C_1$?**
> - $R_3$ (isolation resistor): Prevents high-frequency oscillation by damping the BJT's parasitic base capacitance
> - $R_4$ (feedback resistor): Maintains loop gain accuracy for steady-state operation
> - $C_1$ (compensation capacitor): Introduces a dominant pole to ensure phase margin and prevent oscillation

**Q6: What would happen without the voltage divider ($R_1$, $R_2$)?**
> Without the divider, the full ESP32 DAC voltage (0-3.3V) would appear at IN+. Since $R_{sense} = 0.1$ Ω, the current would be $I_o = V_{in} / R_{sense} = 3.3 / 0.1 = 33$ A, which would instantly destroy everything. The divider scales down $V_{in}$ by ~1/100 to achieve a practical current range.

**Q7: Why use an Op-Amp in this circuit?**
> The Op-Amp provides extremely high gain (~100 dB) that forces $V_{IN-} = V_{IN+}$ (virtual short). This ensures precise current regulation. The error between set and actual current is inversely proportional to the Op-Amp's open-loop gain.

**Q8: Can we use a MOSFET instead of BC547?**
> Yes. A MOSFET would provide lower $V_{DS(sat)}$ (higher compliance) and the gate draws no DC current. However, MOSFETs have higher gate capacitance which may require different compensation values.

---

## 12. Result & Conclusion (Template)

### Result
The Voltage-Controlled Current Source circuit was designed, built, and tested. The measured load current showed a **linear relationship** with the input voltage, with a measured gain of approximately **___ mA/V** (theoretical: 99 mA/V). The voltage at IN− closely tracked IN+ across all measurement points, confirming the Op-Amp's virtual short principle.

### Conclusion
A precision laser driver circuit was successfully implemented using an LM358 Op-Amp and BC547 NPN transistor operating as a Voltage-Controlled Current Source. The circuit demonstrated:
1. **Linear current control** proportional to the input voltage
2. **Stable operation** without oscillation (due to $R_3$, $R_4$, and $C_1$ compensation)
3. **Op-Amp virtual short** verified by $V_{IN-} \approx V_{IN+}$ at all operating points
4. The experimental gain of ~99 mA/V closely matched the theoretical prediction

The experiment validated the importance of current-mode driving for laser diodes and demonstrated the practical design of an analog feedback control loop.
