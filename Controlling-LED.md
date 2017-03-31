To control the led via MQTT

1. Make sure WiFi is configured
2. Setup MQTT Server in GenericServices/MQTT
3. In vESPrino, configure like this:
![](https://cloud.githubusercontent.com/assets/492455/24559159/5e0129d2-1646-11e7-9788-0a3e2f169997.png)
4. Optionaly disable going to sleep mode in vESPrino/Go To Sleep, put it to 0 and save. Else, send the message with "retained" flag, it will be read on the next iteration.
5. Restart

In the example above, the device will listen for messages on s1/cmd
To control the led

send message
```ledcolor <color>```
e.g. 
```ledcolor blue```

supported are
```
red
blue
green
yellow
orange
white
black
pink
lila
violet
mblue
cyan
```
It you can also send a sequence of colors, each color is 333ms. Like this
```ledcolor seqrbrb```
will blink red blue red blue. Letters are:
```
'r': red
'b': mblue
'g': green
'u': green2
'y': yellow
'w': white
'l': lila 
'c': cyan 
'm': mblue
'n': black / none
'd': olD / Previous color
```

you can also control the brightness by adding a number before each letter
```ledcolor seq90r60r90r60r90r60r```
100 is black, 10 is maxmum bightness, 1 is auto brightness based on the built-in light sensor (which needs to be enabled in Settings (and device restarted))


