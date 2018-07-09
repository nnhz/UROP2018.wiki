02/07/2018 Week 3
# Overview
* The sensor node is composed of the sensing circuitry and the monitoring circuitry. The main parts of the node include the sensing block, the actuation block, the MCU, two radio transceivers and the power unit (EH source + rechargeable batteries). Each block has a monitoring circuit in place to measure the current consumption, and the power unit has additional circuitry to measure the voltage generated. The voltage (for power calculation) of the other components will be the Vcc supplied to the load.
* Sensing
    * There will be on-board and external sensors. Sensors operate one at a time instead of simultaneously. Therefore, there is one current sensing IC and an analogue MUX will be used to select the current sensor that is operating. 
* Actuation
    * A monitoring circuit for the whole actuation block (WS2812B LED, buzzer and a few digital pins)
* MCU
    * A monitoring circuit will be used for MCU
* Radio transceivers
    * There are two radio transceivers on the board. Each will have its own monitoring circuit.
* Multiple switches will be used to turn each block ON/OFF individually
    * IC load switches instead of discrete MOSFETs/BJTs are used
    * Cin's are needed for the load switches 
* Current sensing IC will be used and the output from the current sensing IC will be a voltage. This voltage will feed into the ADC of MCU and current can be obtained as  Vout/(gain x Rsense). Voltage consumption of the sensors, radio transceivers and MCU will be Vcc (which comes from the rechargeable batteries after the voltage regulator).

# Sketches - see PDF

# Possible ways to reduce the number of switches used
* If radio transceivers are OFF when sensors are on, a MUX can be used. This will cut down 1 monitoring circuit and 1 switch (sketch in PDF doc)

# Microprocessor selection
	                  STM32L               TI MSP430                 ATMEL SAMD21
* Peripherals	            All have SPI, I2C, UART, digital and analogue inputs
* Maximum fCLK             32 MHz               16 MHz	                  48 MHz
* Active mode 	        214 µA/MHz               ≈100 µA/MHz	             ?
* Sleep mode(with RTC)	  0.9 µA               0.25 µA                   4.06 µA
                      (“standby mode”)         (“LPM3.5”)	      (“standby mode”)
* Wakeup time	           50 µs	         250 µs	                   19.6 µs
 
