# Memory Map of the Display Unit

| Start         | End           | Description |
| ------------- | ------------- | ----------- |
| 0x0000_0000   | 0x0004_0000   | Mirror of 0x0800_0000 - 0x0804_0000 |
| 0x0800_0000   | 0x0800_4000   | Internal flash, reserved for bootloader, 16kB |
| 0x0800_4000   | 0x0804_0000   | Internal flash, application, 240kB |
| 0x2000_0000   | 0x2000_C000   | SRAM, 48kB |
