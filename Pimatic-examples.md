With the [API](https://github.com/koffienl/ESPimatic/wiki/Simple-API) you can communicate with with ESPimatic.Most of the API commands are made to control from Pimatic.
Here are a few examples on how to do stuff in Pimatic for ESPimatic.


# Control the intensity of the LED Matrix with a dimmer slider
Create a dummy dimmer:  
```
    {
      "id": "espimatic-led-dimmer",
      "name": "LED Matrix",
      "class": "DummyDimmer"
    }
```

Create a rule to get the dim value and send to the API:  
`IF $espimatic-led-dimmer.dimlevel gets updated and dimlevel of esp-led-dimmer <= 75% THEN execute "sudo curl --silent --data 'action=matrix_brightness&value={($espimatic-led-dimmer.dimlevel/5)}' http://esp-ip/api > /dev/null"`

# Control relay directly from Pimatic
Create a ShellSwitch device:  
```
    {
      "id": "badkamer-bad-main",
      "name": "Badkamer bubbelbad stroom",
      "class": "ShellSwitch",
      "onCommand": "curl --silent --data 'action=relay1&value=on' http://esp-ip/api",
      "offCommand": "curl --silent --data 'action=relay1&value=off' http://esp-ip/api",
      "getStateCommand": "curl --silent --data 'action=relay1&value=status' http://esp-ip/api",
      "interval": 60000
    },
```
This will result in a normal on/off device that immediately send a on or off command to ESPimatic. It will aks the current status to ESPimatic every seconds, if needed it is corrected in Pimatic.

# Reboot ESPimatic from Pimatic
Create a buttonsdevice:  
```
    {
      "buttons": [
        {
          "id": "RestartEspimatic",
          "text": "Restart ESPimatic"
        }
      ],
      "id": "restart",
      "name": "Restart",
      "class": "ButtonsDevice"
    },
```

Create a rule to send a reboot command when pressed:  
`IF RestartESPimatic button is pressed THEN execute "sudo curl --silent --data 'action=reboot&value=true' http://esp-ip/api > /dev/null"`