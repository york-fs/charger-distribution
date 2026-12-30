# Charger distribution • Rev B protection schedule

The four PPTCs have component selections. The seven plug-in fuse ratings still need load and loom data. The [Keystone 3557-2](https://www.keyelco.com/product.cfm/product_id/296) is a holder. Keep the loose blades separate from the PCBA order. Do not populate from the holder rating.

| Position | Feed and destination | Selection | Evidence still required |
|---|---|---|---|
| F1 | Local logic, U1, both CAN ICs and U2 | [YAGEO SMDH1206B030TF](https://www.digikey.com/en/products/detail/yageo/SMDH1206B030TF/26283796), 300 mA hold, 24 V | Hot hold current, start surge into C2 and capacitors, maximum fault current and D2 coordination |
| F2 | TSAL via J5.2 | Pending | Maximum TSAL, UPS and detector load, startup and smallest connected conductor |
| F3 | Monitor via J8.2 | Pending | Peak display and accessory current, connector and wire limits |
| F4 | AMS indicator via Q4 and J13.2 | [LUTE 0805L050/16XR](https://lcsc.com/product-detail/Resettable-Fuses_LUTE-0805L050-16XR_C22435898.html), 500 mA hold, 16 V | Lamp current, cold inrush and hot hold current |
| F10 | IMD indicator via Q3 and J12.2 | [LUTE 0805L050/16XR](https://lcsc.com/product-detail/Resettable-Fuses_LUTE-0805L050-16XR_C22435898.html), 500 mA hold, 16 V | Lamp current, cold inrush and hot hold current |
| F5 | Shutdown via J7.2 | Pending | Total simultaneous coil and downstream current including pickup, minimum loaded voltage and full loop wire rating |
| F6 | Three fans via J1.4 | Pending | 4–6 A reported total running. Measure simultaneous startup and locked-rotor current versus time. Verify both single contacts and each fan branch. |
| F7 | IMD via J1.5 | Pending | Fitted IMD maximum draw, inrush, manufacturer fuse limit and wiring |
| F8 | AMS via J1.6 plus both reset switches | Pending | AMS including latch coils and both reset paths, inrush and smallest reset wire |
| F9 | Precharge via J1.8 | Pending | Precharge electronics and switched loads, pulse duration and harness limits |
| F11 | J2.4 lamp through Q2 | [Littelfuse 0805L010/24YR](https://www.littelfuse.com/assetdocs/littelfuse-ptc-0805l-datasheet?assetguid=3b1fa5dc-24aa-4363-b543-edb057c2fffa), 100 mA hold, 24 V | Lamp operating current, startup, hot derating and resistance |

The main PSU fuse is F1 on charger-breakout. Record its rating and the supply's short-circuit behaviour separately. The PPTC hold current is temperature dependent and differs from its trip current.

## Release checks

1. Record conductor cross-section, insulation rating, bundle temperature, crimp and connector limits, source voltage range and fault current for each branch. Include reduced wire sizes after fan-out.
2. Compare measured sustained loads and startup waveforms with hot derating and time-current curves for the selected blade family. The [Littelfuse 287 ATOF family](https://www.littelfuse.com/assetdocs/littelfuse_datasheet_287_atof_r2.7.pdf?assetguid=43dcdce8-8ca2-426f-8998-7e566f048d40) is one standard-size candidate. Check interruption capability and clearing energy against the wiring and terminals. A current-limited PSU can leave a fault below a fuse's clearing threshold.
3. For F6, 6 A is 80% of a 7.5 A blade rating. The [charger J1](https://www.te.com/en/product-776163-1.html) and [TSAC J1](https://www.te.com/en/product-776231-1.html) headers each specify 8 A maximum per contact before application derating. A 7.5 A blade can carry more than 8 A for some time. Verify the full curve. If the required startup and fault margins conflict, split the fan feed or revise protection before increasing the rating.
4. Enter the approved blade order code, rating, ambient, measured load and test record for each row before release. Run the [LV checks](power.md) with the correct upstream protection.
