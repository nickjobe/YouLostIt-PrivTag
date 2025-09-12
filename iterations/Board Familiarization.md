# Board Familiarization
We used the STM32L4 development board for this device. Having not used it before and being unexperienced in low level embedded development, the first iteration of the project was fairly simple: To implement 
the LED driver, the Timer driver, and the pattern that the LEDs must blink at.

## Drivers
This being our first real experience with device drivers, bare metal programming, and datasheets, it took us hours to figure out how to implement them. 

### LED Driver
Although we had a conceptual understanding of GPIOs, it is much different from the application. While researching how to do this, and avoiding LLMs to maximize learning,
we learned how the registers worked, what each bit represented, and most importantly how to find the missing information we needed in the reference manual. For the LEDs,
we implemented an initialization function and a setter function.

### Timer Driver
The timer was a bit different from the LED driver. Still unfamiliar with how to search for information in the reference manual, it look a couple hours to implement a seemingly simple device, I mean, how hard
could a timer be? In the timer intitialization function, we chose what clock to read from and which timer to activate. We then disabled the timer, reset the count, cleared the timer state, 
set the prescalar to divide the clock by, enabled the interrupt update bit in the timer register, enabled and set the priority for the interrupt in the Nested Vector Interrupt Controller, and finally enabled the 
timer counter register for the timer. We also made a timer reset function and a set timer function to choose how often we want the timer to go off.

## LED and Timer Application
To test the drivers and implement our first form of "wireless" communication, we set the LEDs to blink the ASCII values of our Student IDs at rate of 20Hz. 
