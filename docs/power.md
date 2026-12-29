# Rev B · Fan supply and copper specification

**Order four layers, 1.6 mm finished board thickness, 1 oz copper on both inner layers and both outer layers.** The KiCad stackup uses 35 µm on all four layers. Confirm finished copper and stackup with the fabricator before release. Some fabricators default to thinner inner layers, including [JLCPCB](https://jlcpcb.com/help/article/jlcpcb-copper-weight). The 17.5 µm case below estimates the effect of half-weight inner copper.

## Current path

J7 pins 9–13 feed the +12 V plane on In2.Cu. The plane supplies F6–F9 directly. Both input pads of F6 join the plane. Both output pads feed J1 pin 4 through the dedicated 12V_FAN pours on In2.Cu and B.Cu. The narrow fan branches go to the indicator and voltage monitor.

In1.Cu carries ground only. The vertical precharge measurement trace and the long monitoring supply run now use the outer layers. The monitoring supply uses two parallel vias at each transition. The routing changes leave the 12 V plane open across the centre of the board. The 3.3 V area around the controller remains separate.

## Estimated positive copper drop

| Inner copper | J7 to F6 input | F6 output to J1.4 | Total at 4 A | Total at 6 A | Copper loss at 6 A |
|---|---:|---:|---:|---:|---:|
| 35 µm | 1.40 mΩ | 0.77 mΩ | 8.7 mV | 13.0 mV | 78 mW |
| 17.5 µm | 2.80 mΩ | 1.03 mΩ | 15.4 mV | 23.0 mV | 138 mW |

A two-dimensional DC model uses the refilled KiCad copper polygons, 35 µm outer copper and resistivity of 1.7241 × 10⁻⁸ Ω·m at 20 °C. The model ties the five input barrels together and each pair of fuse terminals together. It solves the two output pours in parallel. The J7–F6 plane estimate at 35 µm was 1.411, 1.407 and 1.403 mΩ at 0.125, 0.080 and 0.0625 mm grid spacing. The output pours used 0.040 mm spacing. Values depend on actual copper thickness, current sharing and temperature.

The table assumes only the fan draws current. It excludes the return path, barrel resistance, fuse, contacts and harness. At 35 µm, each additional ampere at F7, F8 or F9 adds approximately 1.21, 1.09 or 1.31 mV respectively to the J7–F6 drop in the same plane model. Double those increments for 17.5 µm. Other branches can also add drop. The actual load profile and fan startup waveform are unknown.

## Bench checks before release

1. With the traction system disconnected, use a protected, current-limited LV supply. Verify the populated harness, fuse and contact ratings against the intended load and startup current before energising. Check all five J7 feeds and the return wiring.
2. With a suitable dummy load at the fan output, measure at 4 A and 6 A within the equipment ratings. Probe J7 to the F6 input pad and the F6 output pad to J1.4 separately using Kelvin connections. Record the drop across the fuse and holder, the return drop and the voltage at the load.
3. Repeat with all expected simultaneous loads in representative enclosure and airflow conditions. Record current, ambient and steady temperatures at J7, the plane near the controller, F6, J1 and the harness. Monitor the former constrictions near KiCad coordinates (176, 104) and (137, 139) mm.
4. Capture actual fan startup current and voltage sag at the load and controller with the other loads active. Check for nuisance trips, resets or unintended changes in shutdown status. Compare results with component, harness and system limits before release. Stop if any limit is approached.

These are model results. Physical testing and [temperature-rise assessment](https://www.ipc.org/TOC/IPC-2152.pdf) remain open.
