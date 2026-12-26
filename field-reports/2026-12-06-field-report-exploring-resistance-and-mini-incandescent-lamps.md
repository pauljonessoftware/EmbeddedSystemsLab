# Exploring Resistance and Capacitance Using a Miniature Incandescent Bulb

**Paul A. Jones, Jr.**\
Senior Software Architect & Embedded Systems Engineer\
MSE Software Engineering | BS Electrical Engineering | BS Physics

* **Date:** December 5, 2026
* **Report Number:** 11
* **Project:** EmbeddedSystemsLab
* **Keywords:** Electronics · Circuits · Resistance · Capacitance · RC Circuits · Ohm's Law · C# · Embedded Systems · Model Engineering

---

## Table of Contents

 1. [Abstract](#1-abstract)
 2. [Objective](#2-objective)
 3. [Components and Equipment](#3-components-and-equipment)
    * 3.1 [Component Verification](#31-component-verification)
 4. [Experimental Procedure](#4-experimental-procedure)
    * 4.1 [Experiment A – Direct Battery Connection](#41-experiment-a--direct-battery-connection)
    * 4.2 [Experiment B – Pushbutton-Controlled Circuit](#42-experiment-b--pushbutton-controlled-circuit)
    * 4.3 [Experiment C – Series Resistor Using 9V](#43-experiment-c--series-resistor-using-9v)
    * 4.4 [Experiment D – Capacitor Configuration](#44-experiment-d--capacitor-configuration)
 5. [Experiment E – Resistor Characterization Using a 5V Supply](#5-experiment-e--resistor-characterization-using-a-5v-supply)
 6. [Technical Discussion](#6-technical-discussion)
    * 6.1 [Resistance](#61-resistance)
    * 6.2 [Capacitance](#62-capacitance)
    * 6.3 [The Incandescent Bulb](#63-the-incandescent-bulb)
    * 6.4 [Ohm's Law and Electrical Calculations](#64-ohms-law-and-electrical-calculations)
 7. [C# Programming – Ohm's Law Calculator](#7-c-programming--ohms-law-calculator)
    * 7.1 [Basic Operations](#71-basic-operations)
    * 7.2 [Current Capabilities](#72-current-capabilities)
    * 7.3 [Source Code](#73-source-code)
    * 7.4 [Future Software Enhancements](#74-future-software-enhancements)
    * 7.5 [Current Limitations](#75-current-limitations)
    * 7.6 [Planned Enhancements](#76-planned-enhancements)
 8. [Key Observations](#8-key-observations)
 9. [Lessons Learned](#9-lessons-learned)
10. [Engineering Questions](#10-engineering-questions)
11. [Action Items](#11-action-items)
12. [Engineering Reflection](#12-engineering-reflection)
13. [Key Takeaway](#13-key-takeaway)

---

## 1. Abstract

This experiment investigates the behavior of a miniature incandescent bulb when connected to different DC power sources and circuit configurations. Beginning with a $9\text{ V}$ battery, I introduced a tactile pushbutton switch, a $1\text{ k}\Omega$ resistor, and a $100\ \mu\text{F}$ capacitor to observe their effects on current flow, voltage distribution, energy storage, and load behavior.

After the initial experiments, I verified the bulb's electrical rating as $5\text{ V}$, $0.05\text{ A}$ ($50\text{ mA}$), approximately $0.25\text{ W}$. I then repeated the resistor experiments using the $5\text{ V}$ output available from an Arduino Uno. This provided a more appropriate operating voltage for the bulb and allowed me to investigate how different series resistances affect its illumination.

The experiments also provided an opportunity to develop a small C# console application for performing Ohm's Law calculations. This introduces a software-based approach to supporting electrical experimentation and provides a practical way to reinforce programming skills while studying electronics.

The investigation remains ongoing. The next phase will focus on measuring actual current and voltage in the different circuit configurations and comparing those measurements with theoretical calculations.

---

## 2. Objective

The purpose of this experiment is to investigate the effects of resistance and capacitance on a simple DC circuit using a miniature incandescent bulb as the load.

Specific objectives include:

* Constructing a working battery-powered lamp circuit.
* Introducing a tactile pushbutton switch for user control.
* Observing the effects of series resistance.
* Exploring the effects of introducing a capacitor into the circuit.
* Understanding the relationship between voltage, current, resistance, and power.
* Investigating the energy-storage characteristics of a capacitor.
* Using C# to perform electrical calculations and support experimental analysis.
* Comparing theoretical predictions with actual circuit measurements.

---

## 3. Components and Equipment

| Component | Description |
| :--- | :--- |
| **Initial Power Source** | 9V Battery |
| **Secondary Power Source** | Arduino Uno 5V output |
| **Load** | MECCANIXITY E10 Miniature Incandescent Bulb |
| **Bulb Rating** | 5V, 0.05A, approximately 0.25W |
| **Switch** | 4-Pin Tactile Pushbutton |
| **Resistors** | $1\text{ k}\Omega$ (brown, black, red) and $100\ \Omega$ (brown, black, brown) |
| **Capacitor** | $100\ \mu\text{F}$ Electrolytic Capacitor |
| **Prototyping** | Solderless Breadboard |
| **Wiring** | Assorted Jumper Wires |
| **Measurement Equipment** | Digital Multimeter |
| **Software** | C# Console Application / .NET |

*Table 3-1*

### 3.1 Component Verification

The miniature incandescent bulb was identified as a $5\text{ V}$, $50\text{ mA}$ device.

Using the rated voltage and current, its approximate operating resistance can be calculated:

$$
R = \frac{V}{I}
$$

$$
R = \frac{5\text{ V}}{0.05\text{ A}}
$$

$$
R = 100\ \Omega
$$

The calculated $100\ \Omega$ represents an approximate operating resistance at the bulb's rated conditions. An incandescent filament does not maintain a constant resistance. Its resistance changes as the filament heats and cools.

---

## 4. Experimental Procedure

### 4.1 Experiment A – Direct Battery Connection

<img src="../images/fieldreport11_figure4-1.jpg">

<center>*Figure 4-1: Experiment A – Direct Battery Connection*</center>

The miniature bulb was connected directly to a $9\text{ V}$ battery to verify operation. Rather than immediately constructing a breadboard circuit, the bulb leads were briefly connected to the battery terminals to confirm basic operation.

* **Observation:** The bulb illuminated immediately when the circuit was completed.
* **Conclusion:** The power source, bulb, and wiring could form a complete electrical circuit. The bulb's verified rating is $5\text{ V}$, so the $9\text{ V}$ connection was above its rated operating voltage. This initial test established that the bulb functioned, but it was not an appropriate operating condition for continued testing.

### 4.2 Experiment B – Pushbutton-Controlled Circuit

<img src="../images/fieldreport11_figure4-2.jpg">

*(Figure 4-2: Experiment B – Pushbutton-Controlled Circuit)*

A tactile pushbutton switch was introduced between the battery and the bulb. Prior to construction, a continuity test was performed to identify the internal connections of the switch.

* **Observation:** Pressing the button illuminated the bulb. Releasing the button extinguished the bulb.
* **Conclusion:** The switch provided reliable manual control of the circuit and operated as expected.

### 4.3 Experiment C – Series Resistor Using 9V

<img src="../images/fieldreport11_figure4-3.jpg">

*(Figure 4-3: Experiment C – Series Resistor Using 9V)*

A $1\text{ k}\Omega$ resistor was introduced in series with the incandescent bulb.

* **Observation:** Pressing the pushbutton failed to produce visible illumination.
* **Initial Analysis:** Using Ohm's Law:

$$
I = \frac{V}{R}
$$

A simplified calculation, treating the $1\text{ k}\Omega$ resistor as the dominant resistance, gives:

$$
I = \frac{9\text{ V}}{1000\ \Omega}
$$

$$
I = 0.009\text{ A} = 9\text{ mA}
$$

This calculation assumes the resistor receives the full battery voltage. In the actual circuit, the bulb also contributes resistance, so the current is determined by the combined series resistance.

* **Conclusion:** The resistor appears to have reduced current sufficiently to prevent visible filament illumination. Additional measurements are required to determine the actual voltage across the resistor and bulb.

### 4.4 Experiment D – Capacitor Configuration

The resistor was removed and replaced with a $100\ \mu\text{F}$ electrolytic capacitor. The purpose of this experiment was to investigate how introducing energy storage into the circuit would affect bulb behavior.

* **Observation:** Pressing the pushbutton failed to produce visible illumination.
* **Initial Analysis:** Unlike a resistor, a capacitor stores energy in an electric field and exhibits time-dependent behavior.

When connected to a DC source through a resistive path:

1. Current initially flows while the capacitor charges.
2. Charging current decreases as the capacitor voltage rises.
3. Once fully charged, current approaches zero in an ideal steady-state DC circuit.

If connected in series with the incandescent bulb, the capacitor may have allowed only a brief pulse of current during charging.

The theoretical energy stored in a capacitor is:

$$
E = \frac{1}{2}CV^2
$$

Where:

* $E$ = Energy stored (joules)
* $C$ = Capacitance (farads)
* $V$ = Voltage across the capacitor (volts)

For the $100\ \mu\text{F}$ capacitor at $9\text{ V}$, first convert microfarads to farads:

$$
100\ \mu\text{F} = 100 \times 10^{-6}\text{ F}
$$

Substitute into the capacitor energy equation:

$$
E = \frac{1}{2} \times (100 \times 10^{-6}) \times (9^2)
$$

$$
E = 0.00405\text{ J}
$$

* **Result:** $4.05\text{ millijoules (mJ)}$

This is the theoretical energy stored at $9\text{ V}$. It does not establish how much energy would actually be transferred to the bulb in the experimental circuit.

* **Conclusion:** The experiment introduced the concept of transient response and raised questions regarding charge storage, energy transfer, and bulb illumination thresholds. Additional testing is required to characterize capacitor charging and discharging behavior.

---

## 5. Experiment E – Resistor Characterization Using a 5V Supply

<img src="../images/fieldreport11_figure5-1.jpg">

*(Figure 5-1: Experiment E – Resistor Characterization Using a 5V Supply)*

After verifying the bulb's $5\text{ V}$, $50\text{ mA}$ rating, I repeated the resistor experiments using the $5\text{ V}$ output available from the Arduino Uno. This provided a supply voltage matching the bulb's rated voltage.

### Configuration A – Bulb and Pushbutton

The bulb was connected in series with the pushbutton switch and the $5\text{ V}$ supply.

* **Observation:** Pressing the pushbutton illuminated the bulb brightly. Releasing the button interrupted the circuit.
* **Theoretical Calculation:** Using the bulb's approximate rated operating resistance:

$$
I \approx \frac{V}{R}
$$

$$
I \approx \frac{5\text{ V}}{100\ \Omega}
$$

$$
I \approx 0.05\text{ A} = 50\text{ mA}
$$

This agrees with the bulb's nominal current rating.

* **Measured Current:** The measured current flowing through the circuit was slightly higher at $57\text{ mA}$.
* **Measured Voltage Drop Across the Bulb:** Before the button switch is pressed, the circuit measures $5\text{ V}$ across the switch and $0\text{ V}$ across the bulb. Then when the button switch is pushed, the voltage across the switch drops to $\approx 0\text{ V}$, the bulb illuminates, and the voltage measured across it rises to $3.97\text{ V}$.

A $1\text{ k}\Omega$ resistor was introduced in series with the bulb and pushbutton.

* **Observation:** Pressing the pushbutton failed to produce visible illumination.
* **Theoretical Calculation:** The approximate total series resistance is:

$$
R_T \approx 1000\ \Omega + 100\ \Omega = 1100\ \Omega
$$

Therefore:

$$
I \approx \frac{5\text{ V}}{1100\ \Omega} \approx 0.004545\text{ A} = 4.55\text{ mA}
$$

This theoretical current is approximately one-tenth of the bulb's nominal $50\text{ mA}$ operating current.

* **Measured Current:** The measured current through the circuit after the tactile button switch is pressed is $5.16\text{ mA}$. That is slightly higher than the theoretical current value of $4.55\text{ mA}$.
* **Measured Voltage Drops:**
  * $5.12\text{ V}$ across the $1\text{ k}\Omega$ resistor
  * $0.06\text{ V}$ drop across the bulb (far too low to illuminate it)
* **Conclusion:** The additional series resistance substantially limits current through the bulb. The resulting current is consistent with the observation that the filament did not produce visible illumination.

The $1\text{ k}\Omega$ resistor was removed and replaced with a $100\ \Omega$ resistor. The resistor remained in series with the bulb and pushbutton.

* **Observation:** Pressing the pushbutton still failed to produce visible illumination.
* **Theoretical Calculation:** The approximate total series resistance is:

$$
R_T \approx 100\ \Omega + 100\ \Omega = 200\ \Omega
$$

Therefore:

$$
I \approx \frac{5\text{ V}}{200\ \Omega} = 0.025\text{ A} = 25\text{ mA}
$$

The estimated current is approximately one-half of the bulb's nominal $50\text{ mA}$ operating current.

* **Measured Current:** The current measured through the circuit was consistently $47.5\text{ mA}$. I may revisit this part of the experiment at a later date.
* **Measured Voltage Drops:**
  * Before the button switch is pushed: $5.16\text{ V}$ across the switch.
  * When the button switch is pushed:
    * $0.01\text{ V}$ across the switch
    * $4.94\text{ V}$ across the $100\ \Omega$ resistor
    * $0.62\text{ V}$ across the bulb (far too low to illuminate it)
* **Conclusion:** Although the $100\ \Omega$ resistor allows more current than the $1\text{ k}\Omega$ resistor, it still reduces the estimated current below the bulb's rated operating current. This provides a reasonable explanation for the lack of visible illumination. The calculation is an approximation because the bulb's filament resistance changes with temperature. Actual circuit current and voltage must be measured to characterize the behavior accurately.

---

## 6. Technical Discussion

### 6.1 Resistance

Resistance opposes current flow. When placed in series with a load, a resistor:

* Reduces current.
* Introduces a voltage drop.
* Dissipates electrical energy as heat.

The current in a series circuit depends on the applied voltage and the combined resistance of all components. For the $5\text{ V}$ bulb experiments, the simplified calculations demonstrate how increasing series resistance reduces the current available to the bulb.

### 6.2 Capacitance

Capacitance describes a component's ability to store electrical energy. Unlike a resistor, a capacitor introduces time-dependent behavior into a circuit. A capacitor:

* Charges.
* Stores electrical energy.
* Releases stored electrical energy.
* Influences current flow over time.

The energy stored depends on both capacitance and voltage:

$$
E = \frac{1}{2}CV^2
$$

The $100\ \mu\text{F}$ capacitor used in this experiment stores approximately $4.05\text{ mJ}$ when charged to $9\text{ V}$. Future experiments will investigate how capacitance affects charging and discharging behavior and whether stored energy can produce visible illumination in the miniature bulb.

### 6.3 The Incandescent Bulb

Unlike an LED, an incandescent bulb produces light by heating a filament. Its behavior therefore depends on both electrical and thermal energy.

The filament's resistance changes with temperature. This means that treating the bulb as a fixed $100\ \Omega$ resistor is useful for initial calculations, but it is not a complete model of its behavior. The distinction between cold and hot filament resistance is especially important when investigating startup current and actual operating conditions.

### 6.4 Ohm's Law and Electrical Calculations

Ohm's Law provides a basic relationship between voltage, current, and resistance:

$$
V = IR
$$

The equation can be rearranged to calculate current and resistance:

$$
I = \frac{V}{R} \quad \text{and} \quad R = \frac{V}{I}
$$

These relationships provide a starting point for analyzing circuit behavior. However, calculations based on nominal component values are theoretical estimates. Actual measurements are necessary to determine how a circuit behaves under operating conditions.

---

## 7. C# Programming – Ohm's Law Calculator

The experiments also provided an opportunity to develop a small C# console application for performing Ohm's Law calculations.

### 7.1 Basic Operations

The application provides eight basic operations:

1. Calculate voltage.
2. Calculate current.
3. Calculate resistance.
4. Calculate power.
5. Calculate capacitor energy.
6. Calculate time constant.
7. Calculate voltage divider.
8. Calculate series resistor with bulb.

The application accepts two or three known electrical values and calculates the third. This is a practical way to reinforce C# programming while developing a useful engineering tool.

### 7.2 Current Capabilities

The current implementation provides a single interactive menu loop with nine numbered options, matching the `switch` statement in `Main`:

| Option | Function | Formula |
| :---: | :--- | :--- |
| 1 | Calculate Voltage | $V = I \times R$ |
| 2 | Calculate Current | $I = V / R$ |
| 3 | Calculate Resistance | $R = V / I$ |
| 4 | Calculate Power | $P = V \times I$ |
| 5 | Capacitor Energy | $E = \frac{1}{2}CV^2$ |
| 6 | RC Time Constant | $\tau = R \times C$ |
| 7 | Voltage Divider | $V_{out} = V_{in} \times \frac{R_2}{R_1 + R_2}$ |
| 8 | Series Resistor + Bulb | Estimate using fixed bulb resistance |

*Table 7-1*

* **Input validation:** All numeric entry is routed through the `ReadValue` helper, which:
  * Re-prompts until the input parses as a `double`;
  * Rejects `NaN` and infinite values;
  * Rejects negative values;
  * Rejects zero when `allowZero` is `false` (used for divisors).
* **Output formatting:** The `PrintCurrent` helper displays current in both amperes (`F4`, four decimals) and milliamperes (`F2`, two decimals).
* **Documentation scope:** Options 1–8 correspond to the formulas listed in Table 7-1 and are fully implemented and reproduced in the Section 7.3 source code listing, alongside the input validation and formatting helpers (`ReadValue`, `PrintCurrent`, and `FormatTime`). Option 9 exits the interactive menu loop.

### 7.3 Source Code

```csharp
using System;
namespace OhmsLaw
{
    class Program
    {
        static void Main(string[] args)
        {
            bool running = true;
            while (running)
            {
                Console.WriteLine("\nElectronics Calculator");
                Console.WriteLine("----------------------");
                Console.WriteLine("1. Calculate Voltage        (V = I x R)");
                Console.WriteLine("2. Calculate Current        (I = V / R)");
                Console.WriteLine("3. Calculate Resistance     (R = V / I)");
                Console.WriteLine("4. Calculate Power          (P = V x I)");
                Console.WriteLine("5. Capacitor Energy         (E = 1/2 C V^2)");
                Console.WriteLine("6. RC Time Constant         (tau = R x C)");
                Console.WriteLine("7. Voltage Divider          (Vout = Vin x R2 / (R1 + R2))");
                Console.WriteLine("8. Series Resistor + Bulb   (estimate, fixed bulb resistance)");
                Console.WriteLine("9. Exit");
                Console.Write("\nSelect an option: ");
                string choice = Console.ReadLine();
                switch (choice?.Trim())
                {
                    case "1": CalculateVoltage(); break;
                    case "2": CalculateCurrent(); break;
                    case "3": CalculateResistance(); break;
                    case "4": CalculatePower(); break;
                    case "5": CalculateCapacitorEnergy(); break;
                    case "6": CalculateTimeConstant(); break;
                    case "7": CalculateVoltageDivider(); break;
                    case "8": CalculateSeriesResistorWithBulb(); break;
                    case "9": running = false; break;
                    default: Console.WriteLine("Invalid selection."); break;
                }
            }
        }

        // ---------- Input helpers ----------
        // Reads a number; re-prompts until the input parses.
        // allowZero = false rejects 0 (use for divisors); negatives are always rejected.
        static double ReadValue(string prompt, bool allowZero = true)
        {
            while (true)
            {
                Console.Write(prompt);
                string text = Console.ReadLine();
                if (!double.TryParse(text, out double value))
                {
                    Console.WriteLine("  Please enter a number (e.g. 0.05 or 100).");
                    continue;
                }
                if (double.IsNaN(value) || double.IsInfinity(value))
                {
                    Console.WriteLine("  That value is not valid.");
                    continue;
                }
                if (value < 0)
                {
                    Console.WriteLine("  Value cannot be negative.");
                    continue;
                }
                if (!allowZero && value == 0)
                {
                    Console.WriteLine("  Value must be greater than zero.");
                    continue;
                }
                return value;
            }
        }

        static void PrintCurrent(double amps)
        {
            Console.WriteLine($"Current: {amps:F4} A");
            Console.WriteLine($"Current: {amps * 1000:F2} mA");
        }

        static string FormatTime(double seconds)
        {
            if (seconds >= 1) return $"{seconds:F3} s";
            if (seconds >= 1e-3) return $"{seconds * 1e3:F3} ms";
            return $"{seconds * 1e6:F3} us";
        }

        // ---------- Ohm's Law ----------
        static void CalculateVoltage()
        {
            double current = ReadValue("Enter current (A): ");
            double resistance = ReadValue("Enter resistance (Ohms): ");
            double voltage = current * resistance;
            Console.WriteLine($"Voltage: {voltage:F3} V");
        }

        static void CalculateCurrent()
        {
            double voltage = ReadValue("Enter voltage (V): ");
            double resistance = ReadValue("Enter resistance (Ohms): ", allowZero: false);
            PrintCurrent(voltage / resistance);
        }

        static void CalculateResistance()
        {
            double voltage = ReadValue("Enter voltage (V): ");
            double current = ReadValue("Enter current (A): ", allowZero: false);
            double resistance = voltage / current;
            Console.WriteLine($"Resistance: {resistance:F2} Ohms");
        }

        // ---------- Power ----------
        static void CalculatePower()
        {
            double voltage = ReadValue("Enter voltage (V): ");
            double current = ReadValue("Enter current (A): ");
            double power = voltage * current;
            Console.WriteLine($"Power: {power:F4} W");
            Console.WriteLine($"Power: {power * 1000:F2} mW");
        }

        // ---------- Capacitors ----------
        static void CalculateCapacitorEnergy()
        {
            double microfarads = ReadValue("Enter capacitance (uF): ", allowZero: false);
            double voltage = ReadValue("Enter voltage (V): ");
            double farads = microfarads * 1e-6;
            double energy = 0.5 * farads * voltage * voltage;
            Console.WriteLine($"Energy stored: {energy:F6} J");
            Console.WriteLine($"Energy stored: {energy * 1000:F3} mJ");
            Console.WriteLine($"Energy drawn from source when charging through a resistance: {2 * energy * 1000:F3} mJ");
            Console.WriteLine("  (half is stored, half is dissipated in the resistance)");
        }

        static void CalculateTimeConstant()
        {
            double resistance = ReadValue("Enter resistance (Ohms): ");
            double microfarads = ReadValue("Enter capacitance (uF): ");
            double tau = resistance * microfarads * 1e-6;
            Console.WriteLine($"Time constant (tau): {FormatTime(tau)}");
            Console.WriteLine($"~63% charged after 1 tau:  {FormatTime(tau)}");
            Console.WriteLine($"~99% charged after 5 tau:  {FormatTime(5 * tau)}");
        }

        // ---------- Circuits ----------
        static void CalculateVoltageDivider()
        {
            double vin = ReadValue("Enter input voltage (V): ");
            double r1 = ReadValue("Enter R1 - top resistor (Ohms): ");
            double r2 = ReadValue("Enter R2 - bottom resistor (Ohms): ");
            if (r1 + r2 == 0)
            {
                Console.WriteLine("R1 + R2 cannot both be zero.");
                return;
            }
            double vout = vin * r2 / (r1 + r2);
            double current = vin / (r1 + r2);
            Console.WriteLine($"Output voltage: {vout:F3} V");
            PrintCurrent(current);
        }

        // Models the bulb as one fixed resistance. A real filament's resistance rises
        // with temperature, so treat this as an estimate and confirm with measurements.
        static void CalculateSeriesResistorWithBulb()
        {
            double supply = ReadValue("Enter supply voltage (V): ");
            double series = ReadValue("Enter series resistor (Ohms): ");
            double bulb = ReadValue("Enter assumed bulb resistance (Ohms, e.g. 100): ", allowZero: false);
            double total = series + bulb;
            double current = supply / total;
            double bulbVoltage = current * bulb;
            double bulbPower = current * bulbVoltage;
            PrintCurrent(current);
            Console.WriteLine($"Voltage across resistor: {current * series:F3} V");
            Console.WriteLine($"Voltage across bulb:     {bulbVoltage:F3} V");
            Console.WriteLine($"Bulb power:              {bulbPower * 1000:F1} mW");
            Console.WriteLine("Note: a cold or underpowered filament has lower resistance than its");
            Console.WriteLine("rated value, so real current is likely somewhat higher than shown.");
        }
    }
}
```

### 7.4 Future Software Enhancements

The Ohm's Law console utility now covers eight calculation modes (Options 1–8), centralized input validation via `ReadValue`, formatted current output via `PrintCurrent`, and auto-scaled time formatting via `FormatTime`. With that baseline in place, the next set of enhancements focuses on modeling accuracy, usability, and code structure as the utility evolves toward a reusable library.

### 7.5 Current Limitations

* **Fixed bulb resistance model:** `CalculateSeriesResistorWithBulb` treats the bulb as a constant resistance over the entire run rather than modeling how filament resistance rises from cold to operating temperature.
* **Base-unit inputs only:** Prompts currently request values in volts, amperes, ohms, and microfarads without optional unit prefixes (such as mA, $\text{k}\Omega$, or nF).
* **No session logging or export:** Calculated results and bench parameters are printed to the console only and are not saved for later comparison against DMM readings.
* **Hard-coded menu and switch dispatch:** Adding a new calculation requires updating the menu text in `Main`, adding a `case` branch in the `switch`, and writing a new static method.

### 7.6 Planned Enhancements

* **Two-point (cold/hot) filament model:** Extend `CalculateSeriesResistorWithBulb` to estimate cold resistance versus operating resistance so startup and steady-state current estimates better reflect incandescent behavior.
* **Unit-prefix support:** Allow convenient unit suffixes or prefix selection during input so bench values in mA, $\text{k}\Omega$, or nF do not require manual unit conversion before entry.
* **Calculation logging:** Add optional output logging to a file or structured record so theoretical values can be paired directly with measured circuit data.
* **Unit tests and library extraction:** Add automated unit tests for `ReadValue`, `FormatTime`, and each `Calculate*` routine, and extract core calculation logic into a standalone library (`ECE.Lib`) as recurring patterns emerge across experiments.
* **Table-driven command dispatch:** Replace the manual `switch` statement with a structured command registry or menu definition to make adding new calculations cleaner and less repetitive.

---

## 8. Key Observations

* A direct connection to the original $9\text{ V}$ battery illuminated the bulb.
* A tactile pushbutton provided reliable circuit control.
* A $1\text{ k}\Omega$ resistor prevented visible illumination in the original $9\text{ V}$ experiment.
* Introducing a $100\ \mu\text{F}$ capacitor also prevented visible illumination.
* The bulb was subsequently verified as a $5\text{ V}$, $50\text{ mA}$ device.
* Using a $5\text{ V}$ supply produced bright illumination when the bulb was connected through the pushbutton without an additional series resistor.
* Adding a $1\text{ k}\Omega$ series resistor prevented visible illumination.
* Replacing the $1\text{ k}\Omega$ resistor with a $100\ \Omega$ resistor also failed to produce visible illumination.
* The simplified calculations predict approximately $4.55\text{ mA}$ with the $1\text{ k}\Omega$ resistor and $25\text{ mA}$ with the $100\ \Omega$ resistor.
* The bulb's filament resistance changes with temperature, so its nominal operating resistance is only an approximation.
* C# can be used to perform electrical calculations and support experimental analysis.
* Circuit behavior depends on component interaction rather than individual components alone.

---

## 9. Lessons Learned

* Small changes in circuit construction can produce significant behavioral changes.
* Resistors restrict current and dissipate energy.
* Capacitors store energy and introduce time-dependent behavior.
* The amount of energy stored in a capacitor depends on capacitance and applied voltage.
* Ohm's Law provides a useful starting point but does not tell the entire story.
* Component ratings matter.
* Incandescent bulb resistance changes with filament temperature.
* Theoretical calculations should be compared with actual measurements.
* Software can provide a useful way to model and analyze physical systems.
* Unexpected results often create the best learning opportunities.
* Circuits should be measured rather than assumed.

---

## 10. Engineering Questions

Several questions remain open as the experiment progresses:

1. What is the actual current flowing through the bulb in each resistor configuration?
2. What voltage is dropped across each series resistor?
3. How does the bulb's cold resistance compare with its nominal operating resistance?
4. What is the actual current drawn when the bulb is first energized?
5. How does the $100\ \mu\text{F}$ capacitor charge and discharge through the bulb?
6. Is the stored energy sufficient to produce visible illumination, even momentarily?
7. How closely do the theoretical calculations agree with measured circuit behavior?

These questions will guide the next phase of experimentation.

---

## 11. Action Items

### Component Verification

* \[x\] Verify capacitor capacitance value ($100\ \mu\text{F}$).
* \[x\] Identify bulb voltage rating ($5\text{ V}$).
* \[x\] Identify bulb current rating ($50\text{ mA}$).
* \[x\] Verify capacitor voltage rating.
* \[x\] Confirm capacitor polarity.

### Current and Voltage Measurements

* \[x\] Measure current through the bulb without an additional series resistor.
* \[x\] Measure current through the bulb with the $1\text{ k}\Omega$ series resistor.
* \[x\] Measure current through the bulb with the $100\ \Omega$ series resistor.
* \[x\] Measure voltage across the bulb in each configuration.
* \[x\] Measure voltage across each series resistor.
* \[x\] Measure the $5\text{ V}$ supply voltage under load.

### Software Development

* \[x\] Develop initial C# Ohm's Law calculator.
* \[x\] Add electrical power calculations.
* \[x\] Add capacitor energy calculations.
* \[x\] Add RC time-constant calculations.
* \[x\] Add input validation and error handling.
* \[x\] Use the application to support subsequent bench calculations.

---

## 12. Engineering Reflection

Who knew flipping a light switch could be so educational?

What began as a simple attempt to illuminate a miniature bulb evolved into an exploration of current flow, voltage drop, resistance, energy storage, and transient behavior.

One of the more useful discoveries was the importance of verifying component ratings. Initially, I was experimenting with a $9\text{ V}$ battery without knowing the bulb's actual operating specifications. Once I identified the bulb as a $5\text{ V}$, $50\text{ mA}$ device, I had a much better basis for understanding the results and designing subsequent experiments.

Repeating the resistor experiments with a $5\text{ V}$ supply made the investigation more meaningful. The calculations showed how a series resistor changes the total circuit resistance and reduces the current available to the bulb. The observations were consistent with those calculations, although actual current measurements are still needed.

I also introduced a software component into the investigation. Writing a small C# application to perform Ohm's Law calculations provides a practical way to keep my programming skills sharp while developing tools that support the electronics work. This is an approach I intend to continue. Rather than writing software exercises that have no connection to anything else, I can develop small engineering applications that solve problems encountered at the workbench.

The capacitor experiment remains particularly interesting. A $100\ \mu\text{F}$ capacitor stores a finite amount of energy, but the amount of energy transferred to a load depends on the circuit and its behavior over time. Understanding that relationship will require additional measurement and analysis.

A word of caution: The Arduino has two voltage-out pins measuring $5\text{ V}$ and $3.3\text{ V}$ respectively. The bulb illuminates with either rating, but expected measurements will differ if the wrong one is used. For this experiment, $5.5\text{ V}$ is the expected source value.

The next step is to move beyond theoretical calculations and measure what is actually happening in the circuit. That is where experimentation becomes engineering.

---

## 13. Key Takeaway

Changing the components in a circuit changes more than its physical construction. It changes how electrical energy moves through the system and how the connected load behaves. Understanding those changes requires more than observation. It requires calculation, measurement, and analysis.

**Measure it. Build it. Test it. Document it.**