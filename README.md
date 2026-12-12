# 90 nm Common-Source Amplifier with PMOS Active Load

Schematic design and simulation of a CMOS common-source amplifier in the gpdk090 (90 nm) technology, using **Cadence Virtuoso, Spectre and ViVA**.

> The lab exercise is titled "Cascode Common Source Amplifier". The schematic here has one NMOS driver and one PMOS load, with no cascode transistor.

## Student details

- **Name:** SSS Vijay Kumar
- **Programme:** M.Tech (VLSI & Microelectronics)
- **Roll number:** 226EC1009

## Objective

Design a common-source amplifier with a PMOS active load, then find its DC transfer curve, transient response and voltage gain.

## Key results

| Metric | Value |
|---|---:|
| Input | 10 mVpp, 1 kHz sine |
| Output | ≈ 25 mVpp |
| Voltage gain (transient) | ≈ 2.5 V/V (7.96 dB) |

Pre-layout simulation at 27 °C. Values are read from the plotted waveforms.

## Design

| Device | Model | W / L |
|---|---|---|
| NM0 (driver) | `gpdk090 nmos1v` | 16 µm / 100 nm |
| PM0 (load) | `gpdk090 pmos1v` | 20 µm / 100 nm |

Supplies: VDD = 1.0 V, `gnd` pin at -1.0 V, PMOS gate bias = -500 mV.

### Schematic
![Schematic](schematic/cs_amplifier_schematic.png)

### Symbol
![Symbol](schematic/cs_amplifier_symbol.png)

### Testbench
![Testbench](schematic/cs_amplifier_testbench.png)

### Simulation setup (ADE L)
![ADE L setup](schematic/ade_simulation_setup.png)

| Analysis | Setting |
|---|---|
| DC | V0 swept from -1 V to +1 V |
| Transient | 0 to 5 ms, moderate accuracy |
| AC | 100 Hz to 1 GHz, 20 points per decade |

## Simulation results

### Transient response and DC transfer curve
![Transient and DC](results/plots/transient_and_dc.png)

### Input and output on one axis
![Overlay](results/plots/transient_and_dc_overlay.png)

The output is inverted and about 2.5 times larger than the input. The DC slope at Vin = 0 gives the same gain.

## Documentation

- [Calculations and analysis](docs/CALCULATIONS_AND_ANALYSIS.md)
- [Theory](docs/THEORY.md)
- [Lab report (PDF)](report/cascode_cs_lab_report.pdf). Note: it calls the circuit a cascode, gives the low rail as about -0.8 V (the curve shows about -0.7 V) and lists an AC analysis that produced no usable result.

## How to reproduce

1. Create the schematic with the sizes above, then its symbol and testbench.
2. Set the sources: VDD = 1 V, bias = -500 mV, `gnd` rail = -1 V, sine input 5 mV at 1 kHz.
3. Run the analyses listed above in ADE L with Spectre.

## Method

1. DC sweep of Vin from -1 V to +1 V.
2. Transient analysis for 5 ms.
3. Gain = Vout,pp / Vin,pp.

An AC analysis (100 Hz to 1 GHz) was also set up, but its plot is flat at zero, so no frequency response or bandwidth is reported. A likely cause is that the input source has no AC magnitude set.

## Repository layout

```text
schematic/       schematic, symbol, testbench
results/plots/   waveforms
docs/            calculations and theory
project/         Cadence library (to be added)
report/          lab report (PDF)
```

## Roadmap

- Set the AC magnitude and measure gain and bandwidth
- Add a cascode transistor and compare gain
- Check operating regions of both devices
