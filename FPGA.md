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
* * NOTE: An I/O Bank consists of 50 I/O Blocks (IOBs)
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
* UART TX -- Pin V18 -- IO_L14P_T2_SRCC_14 
* * IO Type = HR
* * IO = I/O pin
* * L14P = Dedicated, input/output; L = Differential pair, 14 = unique pair in the bank, P = positive side of the differential pair
* * T2 = Multi-function, N/A (Direction); This pin belongs to the memory byte group 0-3
* * SRCC = Multi-function, input; These are the clock capable I/Os driving BUFRs, BUFIOs, BUFGs, and MMCMs/PLLs. These pins become regular user I/Os when not needed for clocks.
* * 14 = Bank 14
* UART RX -- Pin AA19 -- IO_L15P_T2_DQS_RDWR_B_14 
* * IO Type = HR
* * IO = I/O pin
* * L15P = Dedicated, input/output; L = Differential pair, 15 = unique pair in the bank, P = positive side of the differential pair
* * T2_DQS = Multi-function, bidirectional; DDR DQS strobe pin that belongs to the memory byte group T0-T3
* * RDWR_B = Multi-function, input; SelectMAP data bus direction control signal for ready (active High) or writing (active Low) configuration data
* * 14 = Bank 14

Below are table references for the I/O Standard supported by the HR I/O Bank Type

![HR IO Standards Table - Part 1](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/HR_IO_Standards_1.png)  
*HR IO Standards Table - Part 1*

![HR IO Standards Table - Part 2](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/HR_IO_Standards_2.png)  
*HR IO Standards Table - Part 2*

![HR IO Standards Table - Part 3](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/HR_IO_Standards_3.png)  
*HR IO Standards Table - Part 3*

Refer to [UG471 - 7 Series FPGAs SelectIO Resources User Guide](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/ref/ug471_7Series_SelectIO.pdf), PDF page 98 (Table 1-55), for additional information.

![Single-Ended HR IOB Diagram](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/Single-Ended_HR_IOB_Diagram.png)  
*Single-Ended HR IOB Diagram*

![Regular HR IOB Diagram](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/Regular_HR_IOB_Diagram.png)  
*Regular HR IOB Diagram*

List of the basic I/O logic resources:
* Combinatorial input/output
* 3-state output control
* Registered input/output
* Registered 3-state output control
* Double-Data-Rate (DDR) input/output
* DDR output 3-state control
* IDELAY provides users control of an adjustable, fine-resolution delay taps
* ODELAY provides users control of an adjustable, fine-resolution delay taps
* SAME_EDGE output DDR mode
* SAME_EDGE and SAME_EDGE_PIPELINED input DDR mode

![Example HR Bank I/O Tile Diagram](https://github.com/jls-22/usb_uart_bridge/blob/main/documents/images/(XC7A200T-1SBG484C)%20FPGA%20HR%20Bank%20IO%20Tile%20Diagram.png)  
*Example HR Bank I/O Tile Diagram*

***
