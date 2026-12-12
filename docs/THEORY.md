# Theory

## Common-source amplifier

The input drives the NMOS gate. A rise in Vin increases the drain current, which pulls Vout down, so the stage inverts.

## PMOS active load

A PMOS with a fixed gate voltage replaces a load resistor. In saturation it presents a high resistance in little area, giving more gain than a small resistor.

Av = -gm,n · (ro,n ∥ ro,p)

## How a cascode differs

A cascode adds a second NMOS between the driver and the output, with its gate at a fixed bias. This raises the output resistance and reduces the Miller effect on the input. The schematic in this repository does not include that transistor.
