# Power Optmization
The first 3 iterations were for functionality. This iteration is to see how we can optimize for power efficiency. To achieve this, we made the following todo list:
- Max out prescalar value for the timer
- Use a low power timer to drive events
- Put the microcontroller in a low power mode(STOP2MODE) in between events
- Turn off LEDs
- Lower system clock speed

A problem we ran into was that the BLE and I2C depended on an 8MHz clock at this point. This is the disadvantage of disregarding power efficiency when programming for functionality. With a tight deadline in mind, 
changing driver settings and testing whether or not the board is still functional would take too long. Instead, we decided to toggle the system clock speed between 100KHz, when BLE and I2C were not in use, and 8MHz.
This was a very quick and easy solution to our problem. 

| What We Changed | Lost Mode (uA) | Found Mode (uA) |
|-----------------|----------------|-----------------|
| Original Code | 2600 (3700 w BLE) | 2100 |
| STOP2MODE incorporation | 2600 (3700 w BLE) | 900 |
| LPTIM1 PRESCALAR = 128 | 2500 (3700 w BLE) | 800 |
| Standby BLE | 2400 (3700 w BLE) | 700 |
| Turning off Peripherals | 2500 (3700 w BLE) | 700 |
|  | AFTER GETTING RID OF LEDS | |
| Toggle clock speed | 80 (1700 w BLE) | 420 |

