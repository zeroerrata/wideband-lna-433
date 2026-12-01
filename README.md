<p align="center">
  <a href="https://zeroerrata.eu"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/zeroerrata-logo-dark.png">
    <img src="images/zeroerrata-logo.png" alt="ZeroErrata" height="56">
  </picture></a>
</p>

<h1 align="center">Wideband LNA 0.1-3 GHz with a 433 MHz SAW filter</h1>

<p align="center"><b>Low-noise amplifier for SDR receivers: SMA in, SMA out, 0.1-3 GHz, with a switchable 433.92 MHz SAW filter.</b></p>

<p align="center">
  <img alt="rev 5" src="https://img.shields.io/badge/release-rev%205-1f6feb">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314cb6">
  <img alt="CERN-OHL-P-2.0" src="https://img.shields.io/badge/licence-CERN--OHL--P--2.0-2ea44f">
  <img alt="4 layers" src="https://img.shields.io/badge/layers-4-555">
</p>

<p align="center">
  <a href="images/renders/hero_iso.png"><img src="images/renders/hero_iso_1200.webp" alt="Wideband LNA 0.1-3 GHz with a 433 MHz SAW filter: 3D render of the board, isometric view" width="820"></a>
</p>

<p align="center">
  <a href="images/renders/top.png"><img src="images/renders/top_1200.webp" alt="Wideband LNA 0.1-3 GHz with a 433 MHz SAW filter: 3D render of the board, top side" width="400"></a>
  <a href="images/renders/bottom.png"><img src="images/renders/bottom_1200.webp" alt="Wideband LNA 0.1-3 GHz with a 433 MHz SAW filter: 3D render of the board, bottom side" width="400"></a>
</p>

## About

A small RF front end for software-defined radio receivers. A slide switch selects either the wideband path (0.1-3 GHz) or a 433.92 MHz SAW filter in front of the low-noise amplifier, so the same board serves as a general-purpose LNA and as a narrowband ISM-band preamplifier. It is powered from USB-C (5 V, power only) or through the RF output coax from the receiver's bias-tee (3.3-5 V); the two supplies are OR-ed by a Schottky pair, so it works on the bench and at the antenna mast.

The RF lines are 50-ohm grounded coplanar waveguide without solder mask on a 4-layer board with ENIG finish, fenced by ground vias, with tapered launches into edge-mount SMA connectors.

## Features

- Qorvo SPF5043Z LNA: NF 0.6-0.84 dB up to 2.2 GHz, gain about 23.5 dB at 0.1 GHz falling to about 10 dB at 3 GHz, OIP3 33-35 dBm
- Switchable RF360 B3760 SAW filter, 433.92 MHz: 320 kHz pass band (about 0.7 MHz at -3 dB), 1.9 dB insertion loss, with its matching network
- Two Skyworks AS179-92LF SPDT switches in series around the filter: about 50 dB leakage suppression, a LED for each mode
- Powered by USB-C 5 V or by bias-tee over the RF OUT coax (3.3-5 V)
- 50-ohm grounded coplanar waveguide (0.345 mm track, 0.3 mm gap, no solder mask), via fences, edge-launch SMA
- Hand-solderable: SOT-343 / SOT-363, 0402 on the RF path, 0603 elsewhere (the SAW needs hot air or a hot plate)

## Specifications

| | |
|---|---|
| Board | 56.0 x 34.0 mm, 4 copper layers, 1.6 mm |
| Finish | ENIG |
| Parts | 51 |
| Release | rev 5, 2026-12-01 |
| Frequency | 0.1-3 GHz (wideband) or 433.92 MHz (SAW) |
| RF connectors | 2 x edge-launch SMA, 50 ohm |
| Supply | USB-C 5 V or bias-tee 3.3-5 V on RF OUT |
| Stackup | 4 layers, 1.6 mm, outer copper 1 oz; RF on the top layer over a solid ground plane |

## Performance (simulated)

RF cascade of the whole board between 50-ohm ports: the routed lines on the real stackup, the switches, coupling and bias parts, the SMA launches. The LNA is modelled from its data-sheet curves, the SAW filter as a behavioural band-pass with its data-sheet insertion loss; a prediction, not a measurement.

| Path | Frequency | Gain | Noise figure | Input match (S11) |
|---|---|---|---|---|
| Wideband | 0.1 GHz | 22.3 dB | 1.25 dB | -10.0 dB |
| Wideband | 433.92 MHz | 19.6 dB | 1.34 dB | -13.2 dB |
| Wideband | 0.9 GHz | 16.6 dB | 1.51 dB | -13.9 dB |
| Wideband | 2.2 GHz | 9.7 dB | 2.17 dB | -14.0 dB |
| Wideband | 3 GHz | 7.0 dB | 2.72 dB | -13.3 dB |
| 433 MHz SAW | 433.77-434.07 MHz | 16.9-17.8 dB | 3.2-3.6 dB | -17.0 dB |

- Over part tolerances (Monte Carlo, 200 draws) every band check holds: wideband gain >= 6 dB, NF <= 3 dB, S11 <= -9 dB over 0.1-3 GHz; SAW path gain >= 14 dB (16.9 dB), NF <= 5.5 dB (3.6 dB) in the passband.
- Rejection of the SAW path relative to 433.92 MHz (data-sheet minimum of the filter): about 31 dB at 430 MHz, 21 dB at 437 MHz, 40-46 dB at 400 / 470 MHz, 51-55 dB from 868 MHz to 2.4 GHz, where the isolation of the two switches, not the filter, sets it.
- The data-sheet model of the LNA has no phase information; its stability factor dips below 1 near the edges of the sweep (mu 0.79), so check the stability with a VNA on the first boards.

## Renders

<p align="center"><img src="images/renders/low_1200.webp" alt="Wideband LNA 0.1-3 GHz with a 433 MHz SAW filter: 3D render of the board, low-angle view" width="600"></p>

Full resolution: [isometric view](images/renders/hero_iso.png), [top side](images/renders/top.png), [bottom side](images/renders/bottom.png), [low-angle view](images/renders/low.png).

## Files

| Folder | Contents |
|---|---|
| [`kicad/`](kicad) | KiCad 10 project: schematic, board, design rules, project libraries |
| [`docs/`](docs) | [schematic.pdf](docs/schematic.pdf), [board_layers.pdf](docs/board_layers.pdf), [assembly_top.pdf](docs/assembly_top.pdf) |
| [`fabrication/`](fabrication) | Gerber and drill files (zip), bill of materials, pick-and-place |
| [`images/`](images) | renders and copper layer pictures |
| [`analysis/`](analysis) | simulation and analysis results: bringup, dfm, hotplug, retpath, sparam, thermal |

## Verification

- 50-ohm RF lines checked by a field solver: 12 RF nets at 50.0-51.6 ohm
- RF chain cascade (gain, noise figure, match) and Monte Carlo over part tolerances: see analysis/sparam
- Thermal map, return paths of the RF nets and a reflow balance check: see analysis/
- Every result is a prediction from design data; the board has not been measured unless stated.

## How to order

1. Upload `fabrication/gerbers_drill.zip` to your PCB fab; the stackup and finish are in the specifications above.
2. For assembly, use `fabrication/bom_jlcpcb.csv` and `fabrication/cpl_jlcpcb.csv` (JLCPCB format) or the KiCad-format `bom.csv` / `pos.csv`.
3. Check part stock and the footprints against the current data sheets before you order.

## Changes from rev 4

- USB plug-in inrush reduced: C13 is now 2.2 uF 50 V 0805 and C15 4.7 uF 50 V 0805, so the charge drawn in the first millisecond drops from up to 113 uC to about 40 uC (USB limit 50 uC). The 0805 parts keep more of their capacitance under DC bias, so the LNA supply filter is as good as before.
- R8, 1 ohm, after the OR diode damps the ring of the cable inductance with the input capacitors at plug-in: the LNA drain voltage now peaks at about 5.1 V, below the SPF5043Z's 5.5 V absolute maximum (rev 4: about 6.5 V on a low-loss cable). Cost: about 55 mV drop at 55 mA. The supply filter also attenuates charger ripple better than rev 4.
- Three fiducials for assembly, and the ZeroErrata logo on both sides. The RF tracks and RF-band vias are unchanged from rev 4.

## Known issues

Found by the design review of this release; boards built from these files carry them:

- Reflow balance: from rev 3 the small ground pads connect through thermal reliefs; nine 0402 / 0603 parts remain at warning level in the reflow check, so use a profile with a 60-90 s soak at 150-180 C and inspect them.
- Parts: the B3760 SAW filter is not stocked by JLCPCB / LCSC (solder it by hand or consign it), and the AS179-92LF switches had little authorised stock in 2026. Check both before ordering.
- Boards of rev 1-4 already built: the LNA drain can ring to about 6.5 V when a low-loss USB cable is plugged in live; plug the cable into the board first and then into the charger, or power the board through the bias-tee.

## Notes

- The renders show the ZeroErrata house look; from rev 3 the fabrication package specifies it too: matte black solder mask, white silkscreen, ENIG.
- The SAW filter has its pads under the body: solder it with hot air or a hot plate.
- Rev 3 uses the B3760 SAW filter instead of the B3790 (obsolete at one distributor): 1.7 dB lower insertion loss and noise figure, a wider pass band (320 kHz instead of about 120 kHz) and less rejection within about 10 MHz of the carrier.

## Licence

Released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0): use, modify, make and sell it, also commercially. Provided as is, without warranty.

---

<p align="center">
  Designed by <a href="https://zeroerrata.eu"><b>ZeroErrata</b></a>: PCB design, verified before it is ordered.<br>
  <a href="https://zeroerrata.eu">zeroerrata.eu</a> · <a href="mailto:hello@zeroerrata.eu">hello@zeroerrata.eu</a>
</p>
