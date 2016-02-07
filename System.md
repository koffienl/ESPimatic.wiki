Here you can edit all the ESPimatic System settings.

[image]

# Security
Enable this option to password protect the ESP. Caution : there is no password reset function! When you forget your username and/or password you can try to erase all the EEPROM settings with the API (you need to know the API key for this). Reflashing your ESP with a new ESPimatic install will not erase EEPROM settings.

**Be warned : this is just a basic protection. The username and password you choose are stored as plain text in EEPROM. After a succesfull login, a cookie will be set with the password in MD5.**

After logging you will get a cookie with a 24 hour lifetime. When you visit any page from ESPimatic during this session, the cookie will be set again to 24 hours from that moment.

* Enable : Select enable to use basic authentication
* Username : enter a username
* Password : enter a password
* API key : When basic authentication is enabled, you need a API key to communicate with the API

# Device Settings
* Use local Bootstrap : Select this option to load all the Bootstrap and jquery files from SPIFFS. Currently ESPimatic will **not** check if all the needed files are available on SPIFFS.
* Device name : You can give your ESPimatic a name. It is only used on the homepage and for future features. mDNS is not supported.
* Enable DeepSleep : Select this option to enable Deep Sleep. Caution : You need to wire GPIO16 with RESET pin on the ESP to be able to wake from sleep. Select what ESPimatic should do on wakeup. Backdoor Variable : enter a variable name you created on Pimatic. When ESPimatic wakes from DeepSleep it will check the value of the variable, when the value is set to 1 it will not go into DeepSleep.

# GPIO Configuration
Here you can select all the available GPIO's you have and/or want to use for ESPimatic. Unselected GPIO's are not selectable for sensors.