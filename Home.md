The following instructions describe how to monitor and record temperature and humidity via IoT cloud.

# Setting up the cloud

Call up the URL palamoa.de in your browser. Then create a user account using the button ''Registrieren''.

Fill in the fields, read and accept the privacy policy and then click on ''Konto eröffnen''

You will receive an email with a confirmation link to the email address you specified. Open the link to activate your account and complete the registration.

Open palamoa.de and login via ''Anmelden'' if you are not already logged in.

Click on ''Add Device'' to add a new device. A new device will appear with the name "Unnamed Device". Click on it, then click the API-KEY tab and memorize the API key.

Click on the device "Unnamed Device" to configure it. Here you can name the device and much more. In this case we have named it ''rpi''.

When you have named your device, click on the API-KEY tab above and copy the API key to the clipboard or memorize the key.

# Setting up the hardware

Next to a Network with Internet access you need following components:

* Raspberry Pi with power supply and network cable
* DHT11 Breakout and Jumper Wire for connection to Raspberry Pi
* Temperature and humidity sensor
First you need an operating system for Raspberry Pi. We are using Raspbian here, which is based on Debian Linux. You can download it from [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/). There you will also find a tutorial for installing it.
After you have booted Raspberry Pi from the SD card you will need to install some additional packages. This is achieved using following commands on the command line.

`sudo apt-get update
sudo apt-get install build-essential python3-dev python3-openssl git python3-setuptools python3-rpi.gpio
git clone https://github.com/adafruit/Adafruit_Python_DHT.git && cd Adafruit_Python_DHT
sudo python3 setup.py install`  
We then create a new file in the home directory  
`cd`  
`nano sensortest.py`  

which contains the following Python script:  
`#!/usr/bin/python3`  
`import RPi.GPIO as GPIO`  
`import time`  
`import Adafruit_DHT`  
`import requests`  
`import json`  

`pin = 4`  
`sensor = Adafruit_DHT.DHT11`  
`apikey = "XXXXXXXXXXXXXXXXXXXXX" # Replace with apikey`  

`# Enable pull up`  
`GPIO.setmode(GPIO.BCM)`  
`GPIO.setup(pin, GPIO.IN, pull_up_down = GPIO.PUD_UP)`  

`while True:`  
`    try:`  
`        humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)`  
`        print("%s°C %s%%" % (temperature, humidity))`  
`        data = {"temperature": temperature, "humidity": humidity}`  
`        r = requests.post('http://palamoa.de/json/' + apikey, data=json.dumps(data))`  
`        if r.status_code != 200:`  
`            print(r)`  
`        time.sleep(60) # Limit of Palamoa  `
`    except Exception as e:`  
`        print("error", e)`  
`        time.sleep(1)`  
In line 10 we replace the "XXXXXXXXXXXXXXXXXXXXX" with the API-Key that we got earlier.  
After we saved this file with  
`chmod +x sensortest.py`  
and given it the necessary permissions for execution, the script can be started with
`./sensortest.py`  
Now the Raspberry Pi sends every minute values for temperature and humidity to the cloud.  


















Coming soon.