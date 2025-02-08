This page will include the design details used for this project.

# Pins Configuration
These are the pins that will be used by the FPGA for this project.

1.  UART TX -- Pin V18 -- IO_L14P_T2_SRCC_14
* * Bank 14 Voltage = 3.3V
* * Direction = Input
* * IO Standard = LVCMOS33
* * * NOTE: FT232 TX is a CMOS output.
2. UART RX -- Pin AA19 -- IO_L15P_T2_DQS_RDWR_B_14
* * Bank 14 Voltage = 3.3V
* * Direction = Output
* * IO Standard = LVTTL
* * * NOTE: FT232R RX is a TTL input with an internal 200k&Omega; pull-up resistor to 3.3V.

# Top Level Block Diagram
[TODO: Insert Top Level Block Diagram]

# Transmit Block Diagram
[TODO: Insert description of each block]

# Receive Block Diagram
[TODO: Insert description of each block]