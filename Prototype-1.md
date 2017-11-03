The first iteration of the project. We used recommended setups for the parts we had alreafy.The sensor may be a simple voltage divider that the ADC pin of the PICAXE will read. We haven't found a sensor so i will use an a potentiometer in its place. Here it is represented by the 1k resistor.  
 
![Sensor Schematic](https://github.com/GaryLazerFinz/ECE-411-Capstone-Practicum/blob/Pictures/TempSensor)  

The motor was driven with a TIP 125 PNP transistor and a 2N2222 NPN. I used 1k ohm and 100 ohm resistors to limit the current. Later the 100 ohm resistor was bypassed to make it actually work.  The 2N2222 might not even be necessary with 5 volts. This setup also requires the PICAXE pin to be off to turn the fan on. A diode disipates  the residual EMF from the motor,  protecting the PICAXE chip.  
![Motor Circuit](https://github.com/GaryLazerFinz/ECE-411-Capstone-Practicum/blob/Pictures/Motor%20Circuit)  

The chip will probably be permanently mounted to the pcb. The ability to easily reprogram the chip will be extremely useful.  
![Programming Circuit](https://github.com/GaryLazerFinz/ECE-411-Capstone-Practicum/blob/Pictures/PICAXE%2008M%20circuit%20(1).png)

The final ugly prototype. 

Top Picture  
![Top](https://github.com/GaryLazerFinz/ECE-411-Capstone-Practicum/blob/Pictures/20171009_090659.jpg)  

Bottom Picture  
![Bottom](https://github.com/GaryLazerFinz/ECE-411-Capstone-Practicum/blob/Pictures/20171009_090729.jpg)  
