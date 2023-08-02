This page contains a comprehensive guide on how you can build your own system using the provided hardware plans, including a list of required components.

# Parts List
The Phosphoros hardware is not sold ready made, instead individual components must be ordered from third parties and assembled by a person with adequate DIY-skills. This section lists all required parts, but required tools, such as a soldering iron and solder are not listed.

## Housing
The Phosphoros hardware is designed to be housed in an aluminum extrusion casing to ensure good shielding. In addition, a custom front plate serves as the user interface and exposes stereo RCA inputs, a USB-B programming port, a 16x2 display as well as 4 buttons which allow the user to interact with the software.

The PCBs are designed to fit into the specific housing listed below. Whilst you can build your own housing, this guide will only outline how to build a Phosphoros system using this 'vanilla' hardware.

| Role  | Amount | Manufacturer | Product Name | Description | 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Shell | 1× | [Bopla](https://www.bopla.de/en/) | [Alubos ABPH 1680-0100](https://www.bopla.de/en/enclosure-technology/alubos/enclosure-profiles-horizontally-divided-1/abph-1680/abph-1680-0100) | Powder-coated aluminium extrusion housing with M3 mounting rail. |
| Back Plate | 1×  | [Bopla](https://www.bopla.de/en/) | [Alubos ABD 1680](https://www.bopla.de/en/enclosure-technology/alubos/cover-1/end-cover-1/abd-1680) | Powder-coated aluminium lid with seal for closing the back side of the housing. |
| Front Plate | 1×  | Custom Milled  | [Plans Available](https://github.com/Bloo-dev/Phosphoros/tree/master/hardware/Fusion360) | Custom Milled element to act as the user interface. |
| Acrylic Sheet | 1× | --- | --- | 70mm × 50mm sheet of 2mm thickness acrylic glass used as a display front glass.
| XLR-3 Socket | 1× | [NEUTRIK](https://www.neutrik.com) | [NC3FD-LX](https://www.neutrik.com/en/product/nc3fd-lx) | Panel-mount XLR-3 socket. Importantly, the DMX XLR-3 ground pin is **not** connected with the chassis. |
| RCA Connector | 2x | [REAN](https://www.rean-connectors.com) | [NYS367](https://www.rean-connectors.com/en/product/nys367-1) | Panel-mount RCA connectors. Use white and red to conform to the [RCA color coding standard](https://en.wikipedia.org/wiki/RCA_connector#Color_coding_in_consumer_equipment). Silver connectors look better on the device.
| M3×12mm Screws | 22× | --- | --- | Zinc coated machine screws, lentil or cylinder head. |
| M3 Nuts | 34× | --- | --- | Used as spaces for the M3×12mm screws. |
| M2×8mm Screws | 4× | --- | --- | Lentil or cylinder head. If not available, cut longer radio screws. |
| M2 Nuts | 12× | --- | --- | Used as spaces for the M2×8mm screws. |
| M3 5mm Spacer | 4× | --- | --- | 5mm body length, overall length 11mm. If not available, shorten the external thread of another 5mm M3 spacer. |
| M2 5mm Spacer | 4× | --- | --- | 5mm body length, overall length 8mm. If not available, shorten the external thread of another 5mm M2 spacer. |
| M3 10mm Spacer | 8× | --- | --- | 10mm body length, overall length 13mm. If not available, shorten the external thread of another 10mm M3 spacer. |

Notably, most of the screws are used to hold circuit boards in place, hence a large head is preferrable for these. The two USB-B Ports are not listed here, as they are secured to the circuit boards, not the housing (at least no directly).

## Printed Circuit Boards
Plans for the Phosphoros PCBs can be found at [`/hardware/`](https://github.com/Bloo-dev/Phosphoros/tree/master/hardware). There are 3 PCBs available, all in the form of a [KiCad](https://www.kicad.org/) project archive:
* `Phosphoros_mainboard.zip`: This PCB holds the main logic components of the light organ. It acts as an Arduino Uno shield and houses the user interface buttons, the audio signal processing and a fully isolated DMX controller.
* `Phosphoros_power-port.zip`: This is a simple USB-B breakout board to be mounted to the housing.
* `Phosphoros_programming-port.zip`: This PCB acts as a data pass-through for a USB-B programming port and has terminals for an external +5V input. If +5V are connected to the programming USB-B port, a relay will switch two contacts.



# Assembly Guide