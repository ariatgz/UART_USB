# UART_USB

Nucleo-F767ZI firmware that turns the board into a USB-to-UART bridge, to be used in place of a USB-to-UART adaptor.

The PC talks to the on-board ST-LINK virtual COM port (USART3). Every byte is forwarded to USART2 and back, so the target (FPGA/NPU) sees a plain 115200 8N1 serial link.

| Signal | Nucleo pin | Header |
|---|---|---|
| Target RX (board TX) | PD5 (USART2_TX) | CN9 pin 6 |
| Target TX (board RX) | PA3 (USART2_RX) | CN9 pin 1 ("A0") |
| GND | GND | GND |

LD1 blinks on PC-to-target bytes, LD2 on target-to-PC bytes.
