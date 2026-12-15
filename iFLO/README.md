# iFLO Reflash #  
  
***Do At Your Own Risk ***  
  
I got tired of the iFLO miscounting my dispenses and leaving me with bottles still containing cleaner that I could not use because they have to be registered and are tracked. I also wanted in integrated into Home Assistant and off the cloud. The iFLO uses a ESP32-S2 SOLO. I mapped out most of the pins. The side interface board has some jacks on the side from what i understand are used with the pro model. there are two H-brides to drive motors. They seem to be Mixic MX08H - 32788Hs, the writing is hard to read  because of the coating. U1 is used to drive the motor that dispenses the cleaner while the U3 output goes to the 5.5mm plug on the side interface board.

Here is everything that I traced out.  
![Pinout.png](https://github.com/demitryk1/SmartHome/blob/main/iFLO/Pinout.png?raw=true) 






### How this differs from the original firmware ###
- No more cloud
- You can reuse the bottles with your own cleaner
- Graphical Web Interface
- You can set the dispense amount; 3, 6, 9, or 12 floz. this will automatically update the dispenses left.
- You can set the Dispense schedule; Off | every 7, 14, or 30 days | on the 1st of the moth | the 1st and the 15th of the month
- The front button operation: hold 1 - 3 seconds it will dispense, hold for 5 - 10 seconds and it will reset the dispenses left
- LED Operation:  
     -- Cloud LED = On when the unit is on and will blink when running a script (dispense or reset dispense count)  
     -- WIFI LED = Solid when connected, Blinking when not connected  
     -- Battery LED = On when 20% or less  
     -- Bottle LED = On if "remaining dispense" count is 0 or bottle is removed
### WARNING Batteries only last 2 days ### 
I don't have any sort of sleep built in. it constantly stays connected to your network. I hard wired mine to be plugged in which is detailed below in the battery bypass section. I wanted mine to always be connected.
    
Webpage Username: iflo       
Webpage Password: iflo1234    
(update the yaml to change)

Here is an image of the dashboard for clarification:

![Dashboard.png](https://github.com/demitryk1/SmartHome/blob/main/iFLO/Dashboard.png?raw=true) 


### What You Need For Flashing ###  
- philps head screwdriver   
- USB_Serial Converter, I used a SH-U09BL_CP2102N
- Something conductive to short the boot pin to ground
- a way to interface to the pins to flash the board, solder some wire or use a helping hands setup.
- the bin or the yaml file

 
### Instructions - ESP32Home Builder ###
- Remove the hose from the unit
- Remove the two screws from the bottom
- Disconnect the 4 plugs from the board, they are color coded so do worry about documenting what went where
- Remove the board housing by removing the two screws holding the board housing in place, press the front button in to clear the casing.
- Remove the board from the button housing
- Attach your USB-serial converter to the pins shown on the pinout image above (VCC, GND, TXD, RXD).
    Note: you may have to reverse the TXD and RXD pins depending on the converter.
- Short the two pads labeled bootloader in the pinout image above (square pad is tied to GPIO 0 - Boot)
- Download the ESP_Home_Builder_iflo.yaml file
- Open ESPHome Builder in Home Assistant, create a new device > advanced set up options > import from file, select the downloaded yaml 
- Modify the secrets to reflect your Wifi Credentials.
- Save
- Plug the USB-Serial Converter into the computer
- Wait about 30 Seconds and remove the boot loader short
- Install!
I've done 2 of these now, I soldered one and i used some helping hands on the other. i found the helping hands to be cleaner.

Helping Hands:
![Helping_Hands.png](https://github.com/demitryk1/SmartHome/blob/main/iFLO/Helping_Hands.png?raw=true) 
  
  
  
### Battery Bypass ###
Since I did NOT put in a sleep function, you either need to add one or hardwire power to the unit. You just need to supply 1.5 VDC to the red connector. Since I do not use anything on the smaller daughter board, I used the larger DC Jack for this purpose. This is probably the most common size (5.5mm x 2.1mm) found on power supplies. I used a USB charging block with a USB to DC5.5x2.1mm cable. You can use any power supply as long as the buck converter can handle the input.

### What You Need For Battery Bypass ###
- DC Power Supply 1A 5V..like a phone charger block.
- USB to 5.5x2.1mm cable...few dollars off amazon
- DC to DC step down buck converter... few dollars off amazon. Just need to make sure you can step it down from whatever your power supply voltage is to 1.5VDC
- Wire
- Soldering stuff
- Multimeter or some way of measuring voltage
- what ever tool is required to adjust your buck converter.. usually a small flat head screw driver 

### Instructions - Battery Bypass ###
- Remove Batteries
- Disconnect 5 pin white cable from the main board. This will not be used again or plugged back in. Doing so may damage the main board since you will be feeding power to the output of second unused MX08H
- Disconnect the red plug from the main board. This comes from the battery compartment.
- Remove the small daughter board from the housing
- Solder about 6 inches of wire to each terminal of the DC jack as shown in the diagram. There is plenty of solder there you don't need to add any. I just applied some flux and heated it till it engulfed the wire.
- Attach these two wires to the Input of your buck converter. Some come with screw terminals some require soldering.
- Attach two more 6 inch wires to the output of you buck converter.
- Attach the output wires of your buck converter to your multimeter leads. Keep them isolated from each other.
- Turn on your multimeter and set to VDC
- Plug in your power supply to the wall and the iFlo DC jack. Your buck converter should be powered and you wires are live. Since the White cable is unplugged there is nothing feeding power to the main board.
- Adjust the buck converter until your multimeter reads 1.5 volt DC. This is the same voltage the batteries provide. This is usually done by the turning the screw on the variable resistor (blue square component with the gold screw on top show in the image below). Some do require quite a few turns. 
- Once the output voltage is set, remove power and detach the multimeter.
#### You Have A few Options for this next Part ####
You need to attach the output wires of the buck converter to the wires of the red plug (Battery Input to the main Board). You can add the same connector and plug directly in to the main board or cut and splice the output wires to the wires of the red plug. This is how i did it.
- Remove the Battery compartment and locate where the wires with the red plug attach.
- Solder the output wires of the buck converter to the same points that the current red plug wires are attached.
- Put the iFlo unit back together. There is plenty of room for the buck converter and wires on the side opposite of the battery compartment. Since it's all plastic, there is no need to worry about the buck leads shorting against anything.
- and you are done!
 
 
![Battery_Bypass.png](https://github.com/demitryk1/SmartHome/blob/main/iFLO/Battery_Bypass.png?raw=true) 








