# Basic Functionality
This was the most substantive iteration of the project. Here, we implemented drivers for the I2C and lsm6dsl accelerometer and created the finite state machine (FSM) for the application.

## I2C Driver
This was the most time consuming part of the project due to the initial unfamiliarity of I2C and the difficulty in interpretting bugs from the logic analyzer. This was the most complicated driver because the
initialization function included configuring GPIO settings, the clock to use, alternate function mode for the GPIO, which alternate function we use, resistor modes, drain modes, and the TIMINGR register to for SCL and SDA hold times to get the
desired frequency of the I2C. The TIMINGR register was especially tricky since we had take into consideration the input clock rate and the the desired SCL rate to determine the hold times. With and MSI clock rate of 
4MHz, our I2C transactions, our original SLC hold times caused many NACKs. We tried many different combinations, testing which SCL rates from 5KHz to 100KHz to find the most successful settings, but it still
resulted in at least a few NACKs. This problem disappeard once we changed the system clock to 8MHz to allow for the implementation of BLE.

### The Transaction Function
The transaction function has two parts, transmission and reception. Since it is the microcontroller that will be transmitting and receiving, we followed these block diagrams provided by the STM32L4 reference manual
and the byte sequences provided by a Texas Instruments document.

| Transmission | Reception |
|--------------|-----------|
| ![I2C Primary Transmission](../images/I2C_Primary_Transmission.png) | ![I2C Primary Reception](../images/!2C_Primary_Reception.png) |
| ![I2C Write Secondary](../images/I2C_Write_Secondary.png) | ![I2C Read Secondary](../images/I2C_Read_Secondary.png) |
