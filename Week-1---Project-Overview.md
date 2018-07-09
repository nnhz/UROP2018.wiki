18/06/2018 Week 1 

# Project Aims 
* To develop an energy aware wireless IoT sensor node to serve as a standard platform for research projects 
* The sensor node should be easy to use and can be fit into the waterproof box 
* To allow for better analysis on energy consumption (rather than a pure estimate) and Energy Neutral Operation to avoid unexpected failure and waste of energy when the battery degrades 
* Rather than monitoring the whole PCB, line-based/component-level measurement should be achieved 

# PCB Features 
* Component-level energy monitoring 
* Component-level power switching 
* Energy-generation monitoring 
* Battery-voltage monitoring 
* Battery-temperature monitoring (optional) 
* Coin-cell power 

# System diagram 
(insert two diagrams)
* Sensing: I2C, SPI, UART, Digital pins, Analogue pins
    * I2C: SCL, SDA
    * SPI: MISO, MOSI, SCK, SS
    * UART: Rx, Tx
* Actuation: Digital lines, LEDs x2 or RGB LED x1, buzzer (small size)
* EH sources (e.g. solar panel), rechargeable batteries and coin-cell battery, sensors and monitoring circuits all on one board

# Discussion
* Microprocessor
    * Power constraint: very low power
    * Need to have the required hardware interfaces
* ENO
    * Ec ≤ Eg to allow for sustainable use
    * To achieve max⁡∑Dt (from t = 1 to t = Nw) with constraints:
        * Dmin ≤ Dt ≤ Dmax
        * 0 ≤ Bt ≤ Bmax
        * Bt = B(t-1) + Eg - Ec
    * Eg: from EH sources, and the energy is stored in rechargeable batteries
    * Ec: sensors, microprocessor, radio transceivers, actuation components and monitoring circuits
* Current sensing
    * As most components are powered with either 5V or 3.3V, a current sensing mechanism is needed to obtain the power consumption
    (insert diagram)






