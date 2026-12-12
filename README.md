# 90 nm Common-Source Amplifier with PMOS Active Load

Schematic design and simulation of a CMOS common-source amplifier in the gpdk090 (90 nm) technology, using **Cadence Virtuoso, Spectre and ViVA**.

> The lab exercise is titled "Cascode Common Source Amplifier". The schematic here has one NMOS driver and one PMOS load, with no cascode transistor.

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

## Simulation results

### Transient response and DC transfer curve
![Transient and DC](results/plots/transient_and_dc.png)

## Method

1. DC sweep of Vin from -1 V to +1 V.
2. Transient analysis for 5 ms.
3. Gain = Vout,pp / Vin,pp.

An AC analysis (100 Hz to 1 GHz) was also set up, but its plot is flat at zero, so no frequency response or bandwidth is reported. A likely cause is that the input source has no AC magnitude set.

## Repository layout

```text
schematic/       schematic, symbol, testbench
results/plots/   waveforms
report/          lab report (PDF)
```

## Roadmap

- Set the AC magnitude and measure gain and bandwidth
- Add a cascode transistor and compare gain
- Check operating regions of both devices
