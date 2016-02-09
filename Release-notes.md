# 0.1.27
* Bug(s) fixed:
    * No login in AP mode when authentication enabled
* Feature(s) added:
    * Receive 433Mhz RF and retransmit to Pimatic homeduino
    * When in AP mode (because of unable to connect to existing WiFi), reboot after 5 minutes

# 0.1.26
* Bug(s) fixed:
    * Uptime timer issue with some ESP's , probably fixed
    * Problem with bootstraplayout on login page
    * Setting a new user/pass when authentication is disabled would set the authentication enabled
    * Reboot from menu not working when logged in
    * Grabage text on new, exmpty variables (please re-save one time a setting to regenerate correct EEPROM checksum after upgrade)
* Feature(s) added:
    * kWh power monitor with interrut sensor
    * Only show configured sensors and devices on root page
    * Added DeepSleep support (see [wiki](https://github.com/koffienl/ESPimatic/wiki/System#device-settings) for more info)

# 0.1.25
* Bug(s) fixed:
* Feature(s) added:
    * Added ADC support
    * Added small version number on navbar

# 0.1.24
* Bug(s) fixed:
    * DHT humidity was not send to pimatic. Fixed.
* Feature(s) added:
    * Added support link in menu
    * Data on root.html will be refreshed every 2 seconds
    * You can give the ESPimatic device a name, this is for internal use only (not for mDNS or something like that).
    * By default the bootstrap and jquery files are loaded from internet, you can store them locally and configure ESPimatic to load from SPIFFS
    * Added basic authentication (caution: password is stored plaintext in EEPROM and as MD5 in cookie!)
    * Moved navbar menu into single js include
    * Fron now on JS, CSS and font files will be automaticly uploaded to a virtual seperate directory (/js , /css and /fonts )

# 0.1.23
* Bug(s) fixed:
    * Wrong version :P
    * Uptime resetted after 24 hours, days added. 365 days ought to be enough for anybody
    * Error message from ESP were missing on DHT page
    * Version upgrade message fixed on all pages
* Feature(s) added:
    * Added relay types for Active High and Active Low
    * Changed some icons into Font Awesome Icons
    * Added multiple file upload for uploading HTML files

# 0.1.22
* Bug(s) fixed:
    * The ESP would connect to previous SoftAP and/or Networks on starting up. Should be fixed now with the use of WiFi.mode()

# 0.1.21
*Feature(s) added:
    * Retrieve relay status through API
    * Retrieve LED Matrix status through API
    * Set initial LED Matrix intenisty in config

# 0.1.2
* Bug(s) fixed:
    * Relays were set to ON at startup, changed to OFF

# 0.1.1
Initial release