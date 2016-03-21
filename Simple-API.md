There is a very simple API over HTTP available to communicate with ESPimatic.
Baiscly you need to contact the URL http://esp-ip/api with up to 3 variables: action, value and api. If you have security enable, make sure you add your api key is extra option.

Example for getting status of relay1 with security enabeld: `http://esp-ip/api?action=relay1&value=status&api=key`


# IR LED
action = ir  
value = [3420,1592,500,1128,464,1160 ...]  
To send a IR command over the IR LED you need to use the api. Find out the raw IR command for your device. You could build a ESP/Arduino with this [library](http://www.righto.com/2009/08/multi-protocol-infrared-remote-library.html) to find the raw IR command.

# LED Matrix
action = [matrix_brightness][matrix_display]  
value = [status][0-15][on-off]  
* matrix_brightness : set or get info about intensity
    * status : use status for requesting current intensity
    * 0-15 Use a value from 0 up to15 to change the intensity of the LED's
* matrix_display : set the LED Matrix power
    * on-off : change the power state of the LED Matrix

# Relays
action = [relay1-4]  
value = [status][on-off]  
* relay1-4 : set or get info about relay 1 to 4
    * status : use status for requesting current state
    * on-off : change the state of the relay

# Reset
action = [reset]  
value = [true]  
Reset all EEPROM information without confirmation

# Reboot
action = [reboot]  
value = [true]  
Restart the ESP without confirmation
