# Updated sketch summary
See PDF

# Pin requirements
| SPI | I2C | UART | Digital | Analogue | Notes |
| --- | --- | --- | --- | --- | --- |
|   | 2 |   |   |   | On-board sensors |
| 1 | 1 | 1 | 2+3 | 2+1 | External sensors + MCU control |
|   |   |   |   | 1 | MCU (current sensing) |
|   |   |   | 4 | 1 | Actuation |
| 1 |   | 1 | 2 | 2 | Radio x2 |
|   |   | 1 |   |   | Configuration header |
|   |   |   | 2 | 3 | Power unit |
| 2 | 3 | 3 | 13 | 10 | Total |
* digital pins are mostly for controlling load switches; analogue pins are all input to ADCs of MCU

* MCU
 