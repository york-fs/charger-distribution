# Charger distribution · Rev B

KiCad 10 · 180 × 80 mm · four copper layers · review build based on d7cb0cf

![Rev B component-side view](docs/render.jpg)

**Before ordering**, specify 1 oz on both inner layers and review the [fan supply checks](docs/power.md). Confirm the three normally open momentary switches and harness labels, complete the [fuse schedule](docs/fuses.md), and check the new H5 location against the enclosure. The design has not been bench tested.

Clone with submodules or run `git submodule update --init --recursive`. Open `charger-distribution.kicad_pro`. The existing main board corners and four corner fixing holes are unchanged. H5 moves from (150, 65) to (146, 65) mm in KiCad coordinates. The local relay and TSAL model files in `models/` come from the team's Latching Board and TSAC Distribution libraries. They are visual references only.

## Harness changes

J1 is the right-angle [TE 776163-1](https://www.te.com/en/product-776163-1.html). J7 retains the 23-way charger-box harness. The 35-way assignments agree by function with the local TSAC distribution revision f6fe40d.

| J1 pins | Functions in pin order |
|---|---|
| 1–3 | GND, GND, GND |
| 4–8 | Fan, IMD, AMS, TSAC detector and precharge 12 V feeds |
| 9–12 | 5V_TSAL, GND, DISCHG, spare |
| 13–15 | BELOW_HV_LIMIT, precharge actual, precharge intended |
| 16–19 | AIR+ actual, AIR+ intended, AIR− actual, AIR− intended |
| 20–23 | Spare, leave open |
| 24–25 | CANFDL, CANFDH |
| 26–29 | AMS_RESET, IMD_RESET, AMS_LIGHT, IMD_LIGHT |
| 30–35 | GND, SDN_AMS_IN, GND, SDN_AMS_OUT, GND, SDN_PRCHG_IN |

J1.11 goes directly to J7.15 and then to J10.2 on charger-breakout 85a0f68. J10.1 on the breakout is ground. This is the DISCHG control line. The charger-box relay and resistor are external and their need and sizing still require validation. The plan calls for a normally closed discharge path if fitted.

J9, J10, J11, J14 and F10 on this board are removed. The AMS and IMD latches now reside in the TSAC. J2 Start, J3/J4/J5 TSAL, J6 E-stop and J8 monitor retain their original housings. J16, J17 and J18 all use the same [black 1×2 Micro-Fit+ header](https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/215/215760/2157601002_sd.pdf) 2157601002 and housing 2157591002. Fit a separate normally open momentary SPST button across pins 1 and 2 of each header.

**Label both ends of each harness.** The three reset plugs also fit other black two-pin headers on this board. Keep the SDN switch electrically separate from both AMS and IMD. Neither SDN pin is ground.

| Header, left to right on the component side | Pin 1 | Pin 2 |
|---|---|---|
| J17 SDN RST | SDN_ESTOP_OUT | SDC_COIL |
| J18 IMD RST | IMD_RESET to J1.27 | 12V_AMS from F8 |
| J16 AMS RST | AMS_RESET to J1.26 | 12V_AMS from F8 |
| J12 IMD IND | IMD_LIGHT | 12V_LIGHTS from F4 |
| J13 AMS IND | AMS_LIGHT | 12V_LIGHTS from F4 |

Neither light signal has a sense circuit. The F4 fuse rating remains **TBD**.

## Shutdown circuit

F5 → J7.2 → charger HVIL → J7.1 → J7.4 → door → J7.3 → J1.31 → TSAC HVIL and AMS/IMD latches → J1.33 → J6.1 → E-stop → J6.2 → K1 contact 14–13 → J1.35.

The J7.1–J7.4 link retains its old local name SDN_DOOR_OUT. It goes to HVIL OUT and DOOR IN on the breakout. Main shutdown current paths are at least 1.5 mm wide. The narrow branches feed voltage monitors and the reset circuit. The fan supply runs from F6 to J1.4 on B.Cu and In2.Cu.

[K1, Omron G2RL-2A DC12](https://omronfs.omron.com/en_US/ecb/products/pdf/en-g2rl.pdf), holds via 24–23. D16 is the flyback diode. No MCU pin drives the coil. Pressing SDN RESET connects the E-stop return to the K1 coil. Once K1 closes, its 24–23 contact bypasses the button and keeps the coil energised after release. Contact 14–13 supplies J1.35. There is no button input to the MCU.

**Limits of the hold circuit**

* If RESET is held closed when upstream voltage returns, K1 can pull in and energise J1.35 without a fresh press.
* An open circuit downstream of K1 can leave its coil energised and J1.35 high. The voltage at J1.35 alone cannot establish downstream continuity. Check the independent charge permissives before use.

## Hardware sense points

| GPIO | Active-high signal |
|---|---|
| PC9, PC10 | F5 output and HVIL return |
| PD2, PC11 | TSAC shutdown input and return |
| PA8, PC12 | E-stop output and K1 output |
| PB7 | Start button |
| PA15 | Start lamp output |

PA8 now senses SDN_ESTOP_OUT through RN1.3–6, RN2.3–6 and C23. RN1.2 is open. RN2.2–7 holds PA9 low, avoiding the UCPD dead-battery pull-down on PB6 (Elcon TX) described in [DS12288, table 12 note 6](https://www.st.com/resource/en/datasheet/stm32g474re.pdf). Update the E-stop input mapping before deploying firmware. Firmware and CubeMX are unchanged.

## Raw 12 V measurement

R17 (39 kΩ), R18 (10 kΩ) and C9 (100 nF) feed U3 pin 14, **PA2 / ADC1_IN3**. PA3 (pin 17) is unused. Select ADC1 channel 3 when updating firmware. The divider samples the input upstream of F1, so it can remain live with logic power off.

At 12 V the expected pin voltage is 2.45 V. At 14.4 V it is 2.94 V. Keep internal pulls disabled and the ADC disconnected until VDDA and VREF+ are valid. Verify pin voltage during startup, brownout and power loss. The FT input limit with the analog switch open does not extend the ADC conversion range. See [ST AN4899 §5.3.6](https://www.st.com/resource/en/application_note/an4899-stm32-microcontroller-gpio-hardware-settings-and-lowpower-consumption-stmicroelectronics.pdf).

## Review changes and checks

- SW1 uses the project SKRPACE010 footprint. The [Alps contact pairs](https://www.tme.com/Document/c2868e0a922fbcb3512869ad7bd0b7de/SKRPACE010.PDF) are joined horizontally. Verify SW1 has no hard short between RESET and ground when released and pulls RESET low when pressed. SW1 resets U3 only. J17 operates K1.
- J2 pin 1 is SW RET and pin 2 is SW FEED via R1. Fit a floating, normally open contact between them. Pin 3 is LED ground and pin 4 supplies the switched, current-limited external 12 V indicator. Test lamp behaviour during MCU reset. The Q1/Q2 circuit is unchanged.
- C6 is now 4.7 µF in 1206. C12/C39 provide 100 nF and 1 µF by VREF+. C18/C40 provide 10 nF and 1 µF by VDDA. Both pins share 3.3 V. Keep the VREFBUF output disabled.
- J15 retains 0.71 mm drills and has 1.06 mm lands. This gives a 0.175 mm ring and a 0.21 mm pad gap. The project minimum ring is now 0.15 mm. Check finished tolerance with the fabricator. [JLCPCB](https://jlcpcb.com/capabilities/pcb-capabilities) lists 0.15 mm as its multilayer 1 oz absolute minimum and recommends 0.20 mm. J15.1 can feed +5 V through D12. Confirm probe compatibility before connection.
- The [TCAN1051HGDRQ1](https://www.ti.com/lit/ds/symlink/tcan1051-q1.pdf) transceivers remain fitted, pin 5 open. D13 and D14 are nearer J1 and J7. D17 protects the monitor branch at J8. Check about 62 Ω per isolated assembled two-ended bus, the longest monitor stub and Elcon TX recessive state during reset. Confirm 250 kbit/s for Elcon against the actual controller configuration. The saved CubeMX file calculates 333333 bit/s for both buses.
- Verify U3 input limits during startup, shutdown, brownouts and loss of 3.3 V. RXD can still reach 5 V with the MCU off. Do not rely on the internal clamps or the charge indicator as a safety interlock.

## Purchasing

The [parts cross-reference](docs/parts.csv) covers 121 fitted positions excluding the five mounting holes. Part numbers were checked against the board and schematic. Stock flags refer to the saved [YFS Standard Components](https://docs.google.com/spreadsheets/d/1bWrf7CoyiQAhjhZdtc1hD7N2mPm3osFhfJUNH1uiRPg/edit) list. Verify stock and substitutions before ordering. External buttons, harness hardware and loose fuses are separate.

## Before ordering and bench use

1. Recheck the final harness and the [1:1 connector layout](docs/fit.svg) at actual size on landscape A4. Measure the 180 mm board width on the print and test all plugs, latch access and H5. Confirm thermal performance at the planned fan load, fuse selection, relay contact duty and sense thresholds. The old production exports and STEP file predate Rev B.
2. With the board unpowered and unplugged, check J1.11, .31, .33 and .35 for unintended continuity to each other and to 12 V. Confirm J1.11–J7.15 continuity and that the E-stop breaks the return.
3. With the harness unplugged, check each button is open at rest, closes on a press and opens on release. Verify each plug label against its button and the table above. Check pin 1 of J16 and J18 against J1.26 and J1.27 respectively, and pin 2 of each against F8. Check J17 against the E-stop return and K1 coil before plugging in. Use a current-limited LV simulator with the traction system disabled, dummy loads and simulated CAN. Check that AMS and IMD each assert only their own reset signal and neither energises K1. Verify the sense inputs and lamp pattern.
4. With the upstream circuit closed, confirm K1 and J1.35 start off. Briefly press RESET and release. Confirm K1 holds and J1.35 stays high. Opening the E-stop must drop K1. With the button released, restoring the upstream circuit must leave K1 off until another press. Check that resetting alone cannot start charging.
5. Open HVIL, door, AMS, IMD and E-stop individually during a simulated charge. With RESET released, K1 must drop and J1.35 must stay low after recovery until reset. Repeat with Start held, a downstream break and lost TSAC CAN. Check that no charge resumes automatically. Verify actual stop frames and heartbeat loss handling at the receiving nodes.
6. Resolve the discharge requirement with the team's authorised HV test procedure. Record the plan's acceptance target of below 60 V in under 5 s. No HV test or rules sign-off is implied by the CAD checks.

KiCad 10.0.6 reported zero ERC errors, zero DRC errors, no unrouted pads and no parity issues. Eight ERC warnings concern six cached capacitor symbols and the two TCAN library references. Five DRC warnings concern four AMPSEAL silkscreen edges and the legacy logo library. Keep the project charger.pretty library with the board.
