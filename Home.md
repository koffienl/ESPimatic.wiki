Welcome to the ESPimatic wiki!

# Current version : 0.1.23

# Supported hardware:
- ESP8266 (highly recommended: 4M flash)
- DS18B20
- DHTxx
- Relays (up to 4)
- IR LED
- 2 8x8 LED Matrix displays (max7219)

# Supported interaction:
- Webbased
- simple HTTP API

# Installing ESPimatic
When installing for the first time, download all the files from the repo to your local PC. Compile the sketch in **Arduino IDE 1.6.5** with ESP8266 boardmanager **2.0.0** (got compilation errors? Check these versions first).
Make sure you select the correct board, so there is enough space for the files on SPIFFS.
Upload the compiled sketch to your ESP.
After booting up the ESP it will in SoftAP mode. SSID is ESPimatic, password is espimatic. Go to http://192.168.4.1 and enter your own wifi credentials, after entering the ESP will reboot with the new wifi settings. Find the IP in your local network (or view on the serial monitor). Go to http://esp-ip and upload all the supplied HTML/JS files in the folder 'Upload this to SPIFFS' to SPIFFS with the presented upload page. If you want you can gzip all the files before uploading.

For the last time, reboot your ESP and go to the http://esp-ip address, it will show you a full GUI where you can configure everything. First: go to Configure -> System -> System and select all the available GPIO's you have on the ESP.
Next, go to Configure -> System -> Pimatic and enter the Pimatic API credentials.

Now you are ready to hook up any sensors you have, and configure them in the corresponding page from the menu.

# Upgrading ESPimatic
When upgrading ESPimatic there are 2 things to upgrade. First the flash. This can be done the same as installing, but if you have enough flash space, you can upload the local compiled BIN to the webpage.
To do this, open the new .INO file in Arduino IDE and choos Sketch -> Export compiled binary. A compile file called ESPimatic.cpp.generic.bin will show in the filder where the .INO file exists. On the ESPimatic site, go to Configure -> System -> Firmware and upload the compiled .BIN file. after uploading it will reboot into the new flash.
The second part is uploading any new or change HTML/JS/CSS files. Go to System -> Filemanager and upload the changed files. You now have succesfully upgraded ESPimatic.