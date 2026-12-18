# SSH Chain (6 Unit Cells): LTspice Simulation

An LTspice model of a Su-Schrieffer-Heeger (SSH) chain built from coupled LC resonators in the microwave range. The chain has 6 unit cells (12 active resonators). One schematic can be switched between the **trivial** and **non-trivial** topological configurations by changing a single parameter, and the reflection coefficient **S11** is read from the driven port.

- **File:** `SSH_6_units.asc`
- **Simulator:** LTspice (schematic format version 4.1)
- **Analysis:** AC sweep, 6 GHz to 16 GHz, 5000 linear points

## Circuit overview

The schematic contains 13 identical LC resonators in a row. Each is a capacitor `C_nom` in parallel with an inductor `L_nom` to ground. The inductors include a 3.5 Ω series resistance (`Rser=3.5`) to model loss.

Neighbouring resonators are coupled by series capacitors that alternate between two values:

| Coupling | Value | Role |
|---|---|---|
| `Ca` | 34 fF | Strong coupling |
| `Cb` | 16 fF | Weak coupling |

Two switches (`S1`, `S2`) select which 12 of the 13 resonators form the SSH chain. This is what changes the chain's end terminations and so its topology.

| | Resonators in chain | Bond pattern from the driven end | Switch states |
|---|---|---|---|
| **Trivial** (`mode=0`) | R1 to R12 | `Ca`, `Cb`, `Ca`, … ending in `Ca` | S1 closed, S2 open |
| **Non-trivial** (`mode=1`) | R2 to R13 | `Cb`, `Ca`, `Cb`, … ending in `Cb` | S1 open, S2 closed |

In the trivial chain both ends terminate on a strong bond. In the non-trivial chain both ends terminate on a weak bond, so edge states appear in the bulk band gap.

Each mode has its own 50 Ω port:

| | Port node | Source | Port resistor |
|---|---|---|---|
| `mode=0` | `T` | `V3` (left port) | `R1` = 50 Ω |
| `mode=1` | `NT` | `V2` (right port) | `R2` = 50 Ω |

The unused port is disabled automatically: its source has AC amplitude 0 and its resistor becomes 100 MΩ.

## Parameters

Defined in the SPICE directives on the schematic:

| Parameter | Value | Meaning |
|---|---|---|
| `L_nom` | 1 nH | Resonator inductance |
| `C_nom` | 163 fF | Resonator capacitance |
| `Ca` | 34 fF | Strong coupling capacitor |
| `Cb` | 16 fF | Weak coupling capacitor |
| `Rser` | 3.5 Ω | Inductor series resistance |
| `mode` | 0 or 1 | Topology selector (see below) |

The switch model is `.model MySwitch sw(Vt=0.5 Vh=0.1 Ron=0.001 Roff=100Meg)`.

The bare resonator frequency is `1/(2π√(L_nom·C_nom))`, about 12.5 GHz. The coupling capacitors load each resonator, so the actual band sits lower, in the region of 11 GHz.

## Switching between trivial and non-trivial modes

Change the single line `.param mode=0` in the SPICE directive block. Everything else (switch control voltages, which port is active, which port resistor is 50 Ω) follows from it automatically.

1. Find the text block containing `.param mode=0`. It is the three-line block starting with `.param V_ctrl1 = …`.
2. Right-click it and choose **Edit Text**, then change the value.
3. Run the simulation.

| Set | Mode | Result |
|---|---|---|
| `.param mode=0` | **Trivial** | S1 closed, S2 open, drive at `T` |
| `.param mode=1` | **Non-trivial** | S1 open, S2 closed, drive at `NT` |

Do not edit `V_ctrl1`, `V_ctrl2`, `R1`, `R2`, `V2` or `V3` by hand. They are all expressions of `mode`.

To overlay both modes in one run, replace `.param mode=0` with a stepped parameter:

```
.step param mode list 0 1
```

Note that the plot expression must then pick the right node for each run (`V(t)` for mode 0, `V(nt)` for mode 1), so it is usually simpler to run the modes one at a time.

## What to plot: S11

This is a one-port reflection measurement, so plot **S11 in dB** at whichever port is active.

| Mode | Active port node | Trace to add |
|---|---|---|
| `mode=0` (trivial) | `T` | `V(t)` |
| `mode=1` (non-trivial) | `NT` | `V(nt)` |

In the waveform viewer, right-click the plot, choose **Add Trace**, and enter an expression. For a source of +1 V AC behind a 50 Ω resistor, the standard expression is:

```
20*log10(abs(2*V(t)-1))     % mode 0
20*log10(abs(2*V(nt)-1))    % mode 1
```

**Check the source polarity.** As drawn, the `+` terminals of `V2` and `V3` are tied to ground, so the sources are inverted. In that case the correct expression is:

```
20*log10(abs(2*V(t)+1))     % mode 0
20*log10(abs(2*V(nt)+1))    % mode 1
```

A quick sanity check is that the circuit is passive, so |S11| must never exceed 0 dB. If your trace rises to about +9.5 dB away from resonance, you are using the wrong sign. Either use the `+1` form above or flip the source orientation in the schematic.

Set the x-axis to linear frequency, 6 GHz to 16 GHz.

## What to expect

- **Trivial (`mode=0`):** no mid-gap resonance. S11 stays close to 0 dB across the band, with only shallow structure from the bulk bands.
- **Non-trivial (`mode=1`):** a distinct dip in |S11| inside the gap, caused by the edge state at the driven end.

A quick nodal-analysis estimate of this circuit puts the non-trivial edge-state dip at roughly 10.9 GHz, a few dB deep. Treat these numbers as a guide only. The exact frequency and depth depend on the LTspice solution and the inductor loss.

Because of the 3.5 Ω inductor loss, the dip is a few dB deep rather than a sharp null. Lowering `Rser` makes it deeper and narrower.

## Notes and tips

- The chain is driven from one end only. The far end is not terminated in a 50 Ω load.
- The switches are voltage-controlled and set up by `V_S1` and `V_S2`. The hysteresis of 0.1 V is irrelevant here because the control voltages are only ever 0 V or 1 V.
- For a clean AC solution, the sweep needs enough points to resolve the narrow edge-state resonance. Keep the 5000-point sweep, or increase it if you narrow the frequency range.
- To explore the physics, vary `Ca` and `Cb` (the ratio `Ca/Cb` sets the gap size) or swap their values to see the topological transition.
- Which mode is "trivial" and which is "non-trivial" was determined from the switch and coupling topology of the schematic: edge bond strong versus weak. Confirm it against your own convention.

## Usage summary

1. Open `SSH_6_units.asc` in LTspice.
2. Set `.param mode=0` (trivial) or `.param mode=1` (non-trivial).
3. Run the simulation.
4. Plot `20*log10(abs(2*V(t)+1))` for mode 0, or `20*log10(abs(2*V(nt)+1))` for mode 1, using the sign that passes the passivity check.
5. Look for the edge-state dip in the non-trivial case.

## License

Add your preferred license here (e.g. MIT).
