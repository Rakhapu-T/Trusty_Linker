# Modular HPPC Test System for Drone LiPo Batteries

*Architecture, block diagram, component explanations and learning resources*

## 1. Goal and test targets

The aim is a reusable, PCB-ready HPPC (Hybrid Pulse Power Characterization) rig that can characterise LiPo batteries used in micro-UAVs through mid-sized drones and small UGVs, with a clear upgrade path for larger packs.

The batteries on the table now:

| Battery | Max discharge current | 10 s pulse at max removes |
| --- | --- | --- |
| 550 mAh, 90C | 49.5 A | \~25% of capacity |
| 550 mAh, 45C | 24.75 A | \~12.5% |
| 1000 mAh, 45C | 45 A | \~12.5% |

Two consequences shape the whole design:

- **Pulses at rated max current are too large for standard HPPC.** A 10 s pulse at max would wreck the 10% SOC-step structure and heat the small cells noticeably. Build the hardware for about 50 A, but make pulse amplitude and duration programmable: for example 10 s at 1–5C, and 1–2 s pulses up to the rated max, with SOC correction between steps.
- **Charge pulses are small.** LiPos typically limit charging to about 1–5C, so charge pulses are roughly 1–10 A. Check each datasheet. This means a regenerative converter is not needed at this scale.

## 2. Recommended architecture

A modular linear system:

- One reusable **control and measurement board** (identical regardless of power level).
- A **linear discharge card** rated about 25 A that can be paralleled to reach 50 A.
- A small **linear charge channel** (roughly 5–10 A).
- A **hardware protection layer** that works independently of firmware.
- Later, for large drones, swap only the power stage for a bidirectional synchronous buck/boost converter or a commercial regenerative load. Controller, measurement and protection stay the same.

Linear stages give clean current with no switching noise and very fast edges, which matters because the ohmic resistance (R0) is extracted from the voltage step right at the start of a pulse. The cost is heat, so the discharge card is designed around MOSFET safe operating area (SOA) and thermal mass.

## 3. System block diagram

Figure 1 shows how the blocks connect: the host PC talks to the controller, the controller sets the discharge and charge currents through DACs and reads back synchronized voltage, current and temperature, and the protection layer can disconnect the battery regardless of what the firmware does.

![[Tab 1 widget.png]]

The controller sets both current references and reads the measurement chain, while the protection latch acts on the contactor and the references without waiting for firmware.

## 4. What each block does and what it contains

### 4.1 Host PC and data logging

**Purpose:** Define the test recipe, start and stop tests, store raw data, and run the post-processing that turns voltage and current traces into R0, R1, C1 and OCV-versus-SOC curves.

**Typical components:**

- A Python toolchain (pyserial or pyvisa for the link, pandas and NumPy for analysis, matplotlib for plots).
- A USB or Ethernet link to the controller. A USB isolator is a cheap way to keep the PC safe from power-stage faults.
- Test recipes stored as YAML or JSON (battery capacity, voltage limits, pulse amplitudes and durations, SOC steps, rest times).

**Design notes:** Keep real-time sequencing on the microcontroller. The PC should never be safety-critical; if it crashes mid-pulse, the controller and hardware limits must still end the pulse.

### 4.2 Controller (MCU and sequencer)

**Purpose:** Run the HPPC state machine (discharge to next SOC step, rest, discharge pulse, rest, charge pulse), generate the current references, sample the measurement chain synchronously, and enforce software limits.

**Typical components:**

- A microcontroller with DMA-driven ADC sampling, hardware timers and a watchdog. Parts with integrated fast ADCs, DACs and op amps (the STM32G4 family is one example) reduce board count.
- An external precision DAC (16-bit class, low offset and drift, for example the TI DAC80501 family) to set the discharge and charge current references.
- Status LEDs, an emergency-stop input, and a USB or Ethernet interface.

**Design notes:** Timer-trigger the ADC so voltage and current are always sampled at the same instant, and log at a much higher rate around pulse edges (for example 10 kS/s or faster) than during rests.

### 4.3 Discharge power stage (linear current sink)

**Purpose:** Pull a programmable, accurately controlled current out of the battery for the discharge pulse and for the slower C/3 SOC-stepping discharge.

**How it works:** A low-offset op amp compares the DAC reference to the voltage across a sense resistor in the MOSFET source path and drives the MOSFET gate until the two match. The MOSFET therefore behaves as a voltage-controlled current sink. Texas Instruments’ programmable current sink circuits (SLAA868, TIDUEB7) walk through exactly this loop.

**Typical components:**

- **MOSFET array:** 6–8 paralleled 60–100 V MOSFETs per 25 A card, chosen for good linear-mode SOA at 10 s pulses (check the datasheet SOA curves, or choose parts specified for linear operation).
- **Source ballast resistors** on every MOSFET so they share current even though their gate thresholds differ and hot spots can form.
- **Gate stopper resistors** and a compensation network (isolation resistor, feedback capacitor) so the loop stays stable with the gate capacitance and the battery and lead inductance.
- **Per-card current shunt and sense amp** for the feedback loop.
- **Master/slave reference:** two cards in parallel share one current reference to reach 50 A.
- **Optional series ballast resistor slot** that takes part of the voltage drop off the MOSFETs, so one card can handle higher cell counts.
- **Heatsink on an aluminum-core (IMS) board**, or a bolt-on heatsink, plus a fan.

**Design notes:** Dissipation is P = I × (V\_batt − V\_shunt). At 50 A it is about 185 W at 1S, 370 W at 2S, 740 W at 4S and 1.1 kW at 6S, ignoring sag. The energy in a 10 s pulse at 6S and 50 A is about 11 kJ, which a roughly 1 kg aluminum heatsink absorbs with a rise of about 12 K, so thermal mass makes pulses feasible. The limit is the MOSFET junction: linear-mode failure is typically a localized hot spot (thermal runaway), which is why SOA margin, ballasting and derating matter more than average power.

### 4.4 Charge channel (linear current source)

**Purpose:** Supply the small charge pulse (and optional CC charging) at 1–10 A without needing a bidirectional converter.

**Typical components:**

- A high-side programmable current source: a first op-amp stage converts the DAC reference to a small reference current, and a second stage mirrors it into a P-channel MOSFET that regulates the load current (TI SLAA867 describes this two-stage topology).
- A fixed supply rail about 2–3 V above the maximum pack voltage (a 6S pack at 25.2 V needs a rail near 28 V).
- A blocking diode or back-to-back MOSFETs so the battery can never back-feed the supply when the channel is off.

**Design notes:** At 5–10 A, dissipation is tens of watts for 10 s, which is easy. The supply must tolerate a sudden load step without overshoot, because the battery is connected when the pulse starts.

### 4.5 Measurement chain

**Purpose:** Capture battery voltage, current and temperature accurately and simultaneously. HPPC results are only as good as these measurements.

**Typical components:**

- **Four-terminal current shunt** (0.5–1 mΩ, low temperature coefficient). At 1 mΩ and 50 A, the shunt drops 50 mV and dissipates about 2.5 W.
- **Precision amplifier or current-sense amp** plus an anti-alias filter in front of the ADC.
- **16-bit or better synchronous ADC** (or simultaneously sampling channels on the MCU).
- **Kelvin (four-wire) voltage sensing** taken directly at the battery tabs, separate from the high-current leads, so lead and contact resistance do not corrupt the R0 measurement.
- **Temperature sensing:** NTC or thermocouple on the cell and on the MOSFET heatsink.
- **Balance-lead monitoring** channels for multi-cell packs.

**Design notes:** At 1 mΩ, a 1 µV offset error is a 1 mA current error, so low-offset amplifiers and a careful layout (Kelvin shunt footprint, short symmetric sense traces, filtered inputs) matter.

### 4.6 Protection layer

**Purpose:** Guarantee a safe state when something fails, independent of firmware. LiPos in a homemade rig deserve respect.

**Typical components:**

- Analog comparators for over-voltage, under-voltage and over-current that trip a latch.
- A hardware maximum-pulse-width timer (for example a monostable) so a stuck firmware cannot hold a pulse on.
- An over-temperature trip from the heatsink NTC.
- A fuse in the battery path and a contactor or disconnect MOSFETs controlled by the latch.
- An emergency-stop input and a watchdog that forces the safe state.

**Design notes:** The safe state is “current references to zero and battery disconnected”. Test every trip with a dummy source before a real LiPo is connected.

### 4.7 DUT interface and fixture

**Purpose:** Connect different batteries repeatably and safely.

**Typical components:**

- Power connectors for common drone types (XT30, XT60, XT90) and JST-XH balance connectors.
- Dedicated Kelvin sense pins at the battery terminals.
- A cell-temperature probe, ideally with an enclosure or thermal chamber, since HPPC results depend strongly on temperature.
- A fire-resistant enclosure or LiPo-safe test area.

### 4.8 Power supplies

**Purpose:** Provide the rails that run the controller, analog circuits, fans and the charge channel.

**Typical components:**

- An isolated auxiliary supply for the analog and control rails (for example 3.3 V, 5 V, ±12 V), with low noise.
- The charge rail (about 28 V for up to 6S).
- A fan supply.

**Design notes:** Use separate analog and power grounds joined at a single star point at the shunt. Switching converters near the measurement amplifiers will show up as noise in your resistance data.

### 4.9 Thermal management

**Purpose:** Keep the MOSFETs inside their SOA and keep the cell at the test temperature.

**Typical components:** Heatsink with thermal mass, fan, thermal interface material, NTCs on the heatsink and board, and firmware plus hardware derating that shortens or reduces pulses as temperature rises.

### 4.10 Optional future power stage (large drones)

**Purpose:** Handle high-voltage, high-current packs where linear dissipation becomes impractical (roughly above 12S or 100 A).

**Typical components:** A bidirectional synchronous buck/boost with current-mode control, a half-bridge gate driver, an inductor and bus capacitors, and isolation if required. Texas Instruments’ TIDA-00476 is a reference design for a bidirectional synchronous buck/boost with MCU control. A commercial regenerative load is the pragmatic alternative.

## 5. HPPC procedure the system must run

The standard profile, scaled to each battery’s rating:

1. Fully charge the battery and rest.
2. Discharge to the next SOC step (typically 10% steps) at about C/3.
3. Rest for about 1 h so the cell relaxes.
4. Apply the 10 s discharge pulse.
5. Rest about 40 s.
6. Apply the 10 s charge pulse (about 75% of the discharge current, within the cell’s charge limit).
7. Repeat from step 2 through the SOC range.

From the voltage response you compute pulse resistances (the instantaneous R0 step, then the slower RC behavior), OCV versus SOC, and power capability. The original PNGV and later INL manuals define this procedure and analysis.

## 6. Suggested PCB partitioning and build order

Partition into boards that can be revised independently:

1. **Control and measurement board:** MCU, DACs, ADC, shunt amplifier, temperature inputs, protection latch.
2. **Discharge power card (IMS or heatsink-mounted):** MOSFET array, ballast resistors, shunt, heatsink, fan.
3. **Charge card:** high-side linear source, blocking diode, charge rail.
4. **DUT interface and backplane:** connectors, fuse, contactor, Kelvin sense pins.

Suggested bring-up:

1. Build and tune one discharge channel at low current against a bench supply and a power resistor.
2. Verify the protection trips with a dummy source.
3. Test with a precision resistor to confirm shunt and amplifier accuracy.
4. Move to a sacrificial small LiPo at low C-rates before attempting full pulses.
5. Add the second discharge card and the charge channel.

## 7. Learning resources

**Linear current sink and source circuits**

- TI Analog Engineer’s Circuit, *Programmable low-side current sink circuit* (SLAA868): https://ti.com/lit/pdf/SLAA868
- TI Analog Engineer’s Circuit, *Programmable high-side current source* (SLAA867): https://ti.com/lit/pdf/SLAA867
- TI reference design (TIDUEB7), op amp plus MOSFET programmable current sink: https://ti.com/lit/pdf/tidueb7
- TI design (STDA041), voltage-controlled current source for electronic loads with fast rise time: https://www.ti.com/lit/pdf/STDA041

**MOSFETs in linear mode (SOA, hot spots, paralleling)**

- ST application note AN4901, *Low voltage MOSFET technology behavior in FBSOA*: https://www.st.com/resource/en/application\_note/an4901-low-voltage-mosfet-technology-behavior-in-fbsoa-stmicroelectronics.pdf
- onsemi AN-4161, *Practical considerations of trench MOSFET stability when operating in linear mode*: https://onsemi.com/pub/collateral/an-4161.pdf
- Infineon application note, *Linear mode operation and safe operating diagram of power MOSFETs* (hosted copy): https://sites.units.it/carrato/didatt/ESD\_web/doc/power/bjt\_mosfet/Infineon\_SOA.pdf
- Electronic Design article on linear-mode MOSFETs in electronic loads: https://www.electronicdesign.com/technologies/power/power-supply/discrete-power-semis/article/21189573/mosfets-withstand-stress-of-linear-mode-operation

**HPPC procedure and data analysis**

- PNGV Battery Test Manual (the original HPPC definition and analysis): https://avt.inl.gov/sites/default/files/pdf/battery/pngv\_manual\_rev3b.pdf
- INL Battery Test Manual for Electric Vehicles (Rev. 3): https://inldigitallibrary.inl.gov/sites/STI/STI/6492291.pdf

**Bidirectional converter (future large-drone stage)**

- TI reference design TIDA-00476, bidirectional synchronous buck/boost with MCU control (search the TI site for the design guide).

**Measurement, amplifiers and general analog design**

- TI Precision Labs video series (op amps, ADCs, current sensing).
- *The Art of Electronics* by Horowitz and Hill (feedback, current sources, thermal design, layout).

**Battery modelling and parameter fitting**

- Gregory Plett, *Battery Management Systems* (Vol. I and II), and his University of Colorado course on battery management algorithms (search for “Algorithms for Battery Management Systems”).

## 8. Open questions

- What is the largest series count (S) you expect to test? It sets the voltage rating, the MOSFET SOA margin and whether the series ballast slot is needed.
- Will you test inside a thermal chamber, or log cell temperature at room conditions?
- Do you want balance-lead monitoring for multi-cell packs on day one?
