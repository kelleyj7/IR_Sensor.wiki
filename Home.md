# IR Sensor
## This project was to build an IR sniffer and then use the codes to produce a simple output

This simple output produced by decoding the IR signal can be seen turning a LED on and off here:
[Youtube](https://youtube.com/shorts/IM0rhG3GuSY?feature=share)


![Untitled drawing](https://user-images.githubusercontent.com/86811108/164085576-ee1f49a2-2528-42e8-8976-a79f3f0d0b78.jpg)

The code provided uses the button press one to turn on the LED and the button press two to turn off the LED.

The code can be found [here](https://github.com/kelleyj7/IR_Sensor/tree/main/IR_Midterm)

The challenge in the embedded system is not the output but in the code that allows the decoding.  In my implementation of the IR sniffer, I used an interrupt timer and a pin interrupt connected to the IR receiver.  Using these in combination to determine the differences between 1.25 ms and 2.5 ms in between pulses.  If there is only a 1.25ms difference then this is a logical 0, but if there is a 2.5ms difference it is a logical 1.  

This array of binary code is then converted to a decimal value which correlates to the outputs of the IR transmitter which can be found on this [page](https://gist.github.com/steakknife/e419241095f1272ee60f5174f7759867).

HOW TO EDIT FOR YOUR USE:

This code only tests the last 4 Hex values of the IR signal as the MP3 IR remote used follows the format FFXXXX. 

To adopt your IR remote find the HEX values for your remote and convert the last 4 to decimal ([This website can help calculate](https://www.rapidtables.com/convert/number/hex-to-decimal.html) )
Then edit the if statements within the main method to the values you calculated 
You can then run different methods within that if statement to complete your tasks
My task was simply turning an LED on and off but using this code you can use it as a starting point.
