# Charger Distribution Board

The charger distribution board connects the charger box to the TSAC while charging. It fuses each 12 V supply, passes the
shutdown circuit through and monitors it.

Rev B, 180 x 80 mm, four copper layers.

## Features

* **Seven Fused 12 V Outputs** with Status LEDs, for the TSAC, TSAL, Monitoring Board and Shutdown Circuit
* **Shutdown Circuit Hold Relay** with Emergency Stop and Reset Button Connections
* **AMS and IMD Lights** Driven on the Board, which Turn On if the Signal Is Lost
* **AMS and IMD Reset Buttons**
* **Start Charge Button** with Light
* **STM32G474 Microcontroller** that Monitors the Supplies and Shutdown Circuit
* **Two CAN FD Buses**: TSAC and monitoring board, and charger
* **14-pin Programming Header**

![Render Preview](docs/render.jpg)

More detail: [fuses](docs/fuses.md), [power](docs/power.md) and [parts](docs/parts.csv).

## Cloning

A recursive clone must be used to download the `kicad-library` repository:

    git clone --recursive https://github.com/york-fs/charger-distribution.git
