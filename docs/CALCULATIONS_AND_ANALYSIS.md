# Calculations and Analysis

All values come from the testbench settings or are read from the plotted waveforms, so treat them as approximate.

## 1. Device sizes

| Device | W | L | W/L |
|---|---:|---:|---:|
| NM0 (NMOS) | 16 µm | 100 nm | 160 |
| PM0 (PMOS) | 20 µm | 100 nm | 200 |

## 2. Gain from the transient response

| Signal | Min | Max | Peak-to-peak |
|---|---:|---:|---:|
| vin | -5.0 mV | +5.0 mV | 10.0 mV |
| vout | ≈ 5.5 mV | ≈ 30.5 mV | ≈ 25.0 mV |

|Av| = 25.0 / 10.0 = **2.5 V/V** = 20·log10(2.5) = **7.96 dB**

The output is inverted (180° phase shift) and centred near 18 mV.

## 3. Cross-check from the DC curve

| Vin | Vout (approx.) |
|---:|---:|
| -0.05 V | 0.148 V |
| 0 V | 0.022 V |
| +0.05 V | -0.102 V |

Slope = (-0.102 - 0.148) / 0.1 = **-2.5 V/V**, which agrees with the transient gain.

## 4. Bias voltages

| Quantity | Value |
|---|---:|
| NMOS VGS = 0 - (-1) | 1.0 V |
| NMOS VDS = 0.018 - (-1) | ≈ 1.02 V |
| PMOS VSG = 1 - (-0.5) | 1.5 V |
| PMOS VSD = 1 - 0.018 | ≈ 0.98 V |

- NMOS is in saturation, since VDS > VGS - Vthn for any positive threshold.
- PMOS is in saturation only if |Vthp| ≥ VSG - VSD ≈ 0.52 V. If its threshold is lower, it is in triode, which would lower the gain. Confirm with the DC operating point in ADE.
- VSG = 1.5 V is above the nominal rating of a 1 V device.

## 5. Small-signal model

Av = -gm,n · (ro,n ∥ ro,p)

gm and ro were not extracted from the simulator, so no numeric check against this formula is given.

## 6. Still to be measured

- AC gain and bandwidth
- DC operating point (gm, ro, region of each device)
- Power consumption
