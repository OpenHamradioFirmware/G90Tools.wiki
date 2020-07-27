# Display Unit

## Hardware and IOs

TODO: Map which GPIOs these are connected to

- ST7735 probably
- Push buttons
- Rotary encoders with push buttons
- UART tele jack
- Headphone tele jack
- DB-9 connector to Main Unit

## Display Unit Pinout
STM32F103RCT6 - QFP64

| Pin nbr | Pin name | Description                       |
| --------|----------| --------------------------------- |
| 29      | PB10     | USART3 TX - Tele jack on the side |
| 30      | PB11     | USART3 RX - Tele jack on the side |


# Main Unit

## Hardware and IOs

TODO: Map which GPIOs these are connected to

Connectors:
- ANT - Antenna out
- KEY - CW keyer
- COMM - UART for flashing the unit
- I/Q - Raw IQ out
- ACC - Multiple signal connector (TODO: Document this)
- DB-9 connector to Display Unit

IOs:
- Relays connected to the antenna tuner
- ...

## Pinout for the Main Unit


STM32F429ZGT6 - LQFP144

| Pin nbr | Pin name | Description                       |
| --------|----------| --------------------------------- |
|         |          | USART? TX - COMM tele jack        |
|         |          | USART? RX - COMM tele jack        |
