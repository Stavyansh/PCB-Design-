# PCB Design

PCBs designed in Altium Designer, mostly for the IRC26 rover with Team Vyadh. Each board page shows the schematic, the layout, the 3D model or fabricated board, and then design notes: parts, power, pinout and connectors.

## Fabricated

| Teaser | Board |
| --- | --- |
| <img src="shakti-pdb/images/assembled.jpg" width="140"/> | [Shakti V1: 24 V PDB with isolated current sensing](shakti-pdb/)<br>12-XT60 main bus plus six current-sense channels using WCS1700 Hall sensors (±70 A), with dedicated L7805 5 V sensor supplies kept clear of motor noise. Assembled and powering six 20 A motor drivers on the bench. |
| <img src="stm32-lora-devboard/images/fabricated-1.jpg" width="140"/> | [Vayu: LoRa + STM32F103 dev board](stm32-lora-devboard/)<br>4-layer STM32F103 + RFM95W board with USB-C, CAN, an eFuse front end and a separate LoRa supply rail. Partly assembled. |
| <img src="stm32f103-can-node/images/fabricated-1.jpg" width="140"/> | [STM32F103 CAN node](stm32f103-can-node/)<br>Minimal STM32F103 CAN node with a TPS25944 eFuse, SWD/UART/CAN headers. |
| <img src="lora-telemetry-board/images/fabricated-1.jpg" width="140"/> | [Raven: LoRa telemetry board](lora-telemetry-board/)<br>Blue Pill carrier with an RA-02 (SX1278) LoRa module and inline CAN passthrough. |
| <img src="can-hub/images/fabricated-1.jpg" width="140"/> | [CANstar: CAN hub](can-hub/)<br>Blue Pill + one TJA1050 fanned out to 8 powered CAN ports for the rover's on-board laptop. |
| <img src="pdb-splitter/images/fabricated-2.jpg" width="140"/> | [PDB splitter (Tritium / Trident)](pdb-splitter/)<br>3 inputs to 6 XT60 outputs with a 1 mΩ shunt per channel and voltage sensing. Two revisions fabricated. |
| <img src="power-distribution-board/images/fabricated-1.jpg" width="140"/> | [Sirius: 24 V PDB with high-side shunt sensing](power-distribution-board/)<br>Rover PDB, rev 2: eight XT60 outputs, each with a 0.1 mΩ high-side current shunt, MOSFET reverse-polarity protection and an exposed-copper bus. |
