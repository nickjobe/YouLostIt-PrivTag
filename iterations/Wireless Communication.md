# Wireless Communication
Here, we used the Application Command Interface to make command and event packets. Even with documentation, this was tricky. Not being familiar with the Bluetooth documentation and not 
having any experience with Bluetooth prior to this made it a bit difficult. There were things that we couldn't find in the documentation and therefore didn't know were missing causing many failures. It wasn't
until we tediously looked at example command and event packets that we were able to recognize patterns and make inferences from those patterns. An example of an issue was that although we knew we had to include
the parameter length, in a command code, we did not know we also had to include the return parameter length. This caused us to use the incorrect parameter length, as return parameter length was itself a parameter,
but it also shifted the bits we were trying to send causing errors. We had to read in between the lines to know what we were missing, but once we knew, it was pretty straightforward. We successfully implemented the
BLE communication, rendering the blinking LEDs obsolete. 
