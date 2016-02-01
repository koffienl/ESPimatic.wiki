Here you can configure a attached MAX7219 matrix. Only 2 connected matrices are supported (not 1, not 3 ;) ).
When connecting the MAX7219 to the ESP you must use 3 data GPIO's. You should connect CLK to GPIO14 and DIN to GPIO13 , CS is free to configure 

[image]

* Enable : Turn the use of the matrix on or off
* Pin : Select the connected GPIO for the CS pin
* Show on matrix :
    * Nothing : Nothing will be showed, only stacking dots when connecting to WiFi and the letters OK after booting up (or AP when in SoftAP mode).
    * DS18B20 : Show the temperature from the DS18B20 sensor. The value gets updated with the interval setting for the DS18B20.
    * DHT Temperature : Show the temperature from the DHTxx sensor. The value gets updated with the interval setting for the DHTxx.
    * DHT Humidity : Show the humidity from the DHTxx sensor. The value gets updated with the interval setting for the DHTxx.
* Default intensity : Select the default intensity for the LED Matrix. The intensity can ben overruled with the API, but will fall back to this value on a reboot.