# Artix 7 FPGA

This page will cover the basic functionality of the FPGA used in the Nexys Video development board. The primary focus will be with the necessary resources needed for the USB to UART bridge project.

## Artix 7 XC7A200T-1SBG484C

### Part Number Breakdown
* XC7A200T - Device Type - XC7A = Artix 7
* 1 - Speed Grade
* * Refer to [DS181 - DC and AC Switching Characteristics](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/ref/ds181_artix7_switching_characteristics.pdf)
* SB - Package Type - Flip-Chip Lidless BGA (0.8 mm Pitch) 
* G - Pb-Free Markings
* 484 - Number of pins
* C - Temperature Range - Commercial = Tj = 0C to +85C

![Part Number Breakdown](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/(XC7A200T-1SBG484C)%20FPGA%20Part%20Number%20Breakdown.png)  
*Part Number Breakdown*

### Features and Capabilities Summary
* Logic Cells = 215,360
* Configurable Logic Blocks (CLBs)
* * Slices = 33,650
* * * Each slice contains:
* * * * 4 LUTs 
* * * * 8 Flip-Flops
* * * * Some slices can use their LUTs as distributed RAM or Shift Register LUTs (SRLs) 
* * Max Distributed RAM (Kb) = 2,888
* DSP48E1 Slices = 740
* * Each DSP Slices contains:
* * * Pre-Adder
* * * 25 x 18 Multiplier
* * * Adder
* * * Accumulator
* Block RAM Blocks
* * 18 Kb = 730
* * 36 Kb = 365
* * Max Kb = 13,140
* * **NOTE:** Block RAMs are fundamentally 36 Kb in size; each block can also be used as two independent 18 Kb blocks
* Clock Management Tile (CMT) = 10
* * Each CMT contains one Mixed-Mode Clock Manager (MMCM) and one Phased-Locked Loop (PLL)
* PCIe = 1
* * Support up to x4 Gen 2
* Gigabit Transceiver Ports (GTPs) = 16
* XADC Blocks = 1
* Total I/O Banks = 10
* * Does not include configuration Bank 0
* Max User I/O = 500
* * Does not include GTP transceivers

Additional notes specific to the package used by the Nexys Video development board.
* Can combine 4 GTP
* Total High-range (HR) I/O = 285
* * Can support I/O voltage from 1.2V to 3.3V

![Features and Capabilities Summary](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/(XC7A200T-1SBG484C)%20FPGA%20Part%20Number%20with%20Device-Package%20Information.png)  
*Features and Capabilities Summary*

### Artix 7 FPGAs Device Diagram
See below for the different device diagrams.

![FPGA Pinout Diagram](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/(XC7A200T-1SBG484C)%20FPGA%20Pinout%20Diagram.png)  
*FPGA Pinout Diagram*

![FPGA I/O Banks and Memory Groupings Diagrams](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/(XC7A200T-1SBG484C)%20FPGA%20IO%20Banks%20and%20Memory%20Groupings.png)  
*FPGA I/O Banks and Memory Groupings Diagrams*

![FPGA Power and GND Placement Diagram](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/(XC7A200T-1SBG484C)%20FPGA%20Power%20and%20GND%20Placement.png)  
*FPGA Power and GND Placement Diagram*

## Pins Associated with this Project
This section will include the pins on the FPGA needed for this project based on the Nexys Video development board schematics.

The USB to UART connections are as follows:

**micro USB connector (J13) <---> FT232R (IC16) <---> Artix 7 XC7A200T-1SBG484C (IC20)**

![micro USB to FT232R IC connection](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/USB_UART_Connector.png)  
*micro USB to FT232R IC connection*

![UART RX connection to the Artix 7 FPGA](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/UART_RX_FPGA.png)  
*UART RX connection to the Artix 7 FPGA*

![UART TX connection to the Artix 7 FPGA](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/UART_TX_FPGA.png)  
*UART TX connection to the Artix 7 FPGA*

The schematics do not show any external pull-up or pull-down resistors connected to the UART nets. 

### FT232R - USB to UART IC
It appears that the FTDI FT232R 32-pin IC (IC16) is doing the conversion between USB 2.0 and UART. The following information is based on the development board schematics and the FT232R datasheet:
* **UART RX = input** to the FT232R IC
* * Input pins have an internal 200k Ohms pull-up resistor to VCCIO (3.3V).
* **UART TX = output** to the FT232R IC
* It is not USB bus powered. It is internally powered by the VCC5V0 voltage rail.
* The UART interface and CBUS group pins are powered by the internal LDO regulator at **+3.3V**.
* External reset pin is disabled by being left floating.
* * **Need to verify by visually inspecting the development board.**
* CBUS0 and CBUS1 are used as the factory default configuration of **TXLED#** and **RXLED#**.
* Internal oscillator (12 MHz) is being used, since no external oscillator is available in the design. 

### XC7A200T-1SBG484C - Artix 7 FPGA 
The following information is based on the FPGA pins used by the FT232R IC for the USB to UART conversion:
* UART TX/RX belong to I/O bank xx.
* Logic levels supported for these pins are xxx
*  

***
