The following instructions describe how to monitor and record temperature and humidity via IoT cloud.

# Setting up the cloud
  


Call up the URL palamoa.de in your browser. Then create a user account using the button ''Registrieren''.  

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_1.png" alt="Palamoa Cloud" width="600">

***

Fill in the fields, read and accept the privacy policy and then click on ''Konto eröffnen''  

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_2.png" alt="Palamoa Cloud" width="600">

***


You will receive an email with a confirmation link to the email address you specified. Open the link to activate your account and complete the registration.  

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_3.png" alt="Palamoa Cloud" width="600">  

***


Open palamoa.de and login via ''Anmelden'' if you are not already logged in. 
 
<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_4.png" alt="Palamoa Cloud" width="600">

***


Click on ''Add Device'' to add a new device. A new device will appear with the name "Unnamed Device". Click on it, then click the API-KEY tab and memorize the API key.  

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_5.png" alt="Palamoa Cloud" width="600">

***


Click on the device "Unnamed Device" to configure it. Here you can name the device and much more. In this case we have named it ''rpi''.  

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_6.png" alt="Palamoa Cloud" width="600">

***

When you have named your device, click on the API-KEY tab above and copy the API key to the clipboard or memorize the key.
  
<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_7.png" alt="Palamoa Cloud" width="600">

***


# Setting up the hardware

Next to a Network with Internet access you need following components:

* Raspberry Pi with power supply and network cable
* DHT11 Breakout and Jumper Wire for connection to Raspberry Pi
* Temperature and humidity sensor
<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/RaspberryPiPalamoa1.jpg" width="450">  
<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/RaspberryPiPalamoa2.jpg" width="450">  
<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/RaspberryPiPalamoa3.jpg" alt="Palamoa Cloud" width="450">  

#Installation of the software


First you need an operating system for Raspberry Pi. We are using Raspbian here, which is based on Debian Linux. You can download it from [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/). There you will also find a tutorial for installing it.
After you have booted Raspberry Pi from the SD card you will need to install some additional packages. This is achieved using following commands on the command line.

`sudo apt-get update`  
`sudo apt-get install build-essential python3-dev python3-openssl git python3-setuptools python3-rpi.gpio`  
`git clone https://github.com/adafruit/Adafruit_Python_DHT.git && cd Adafruit_Python_DHT`  
`sudo python3 setup.py install`  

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
# Setting up the device

Click on the device that you created earlier. Here you should see the incoming JSON data that Raspberry Pi sends to Palamoa.
  
<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_8.png" alt="Palamoa Cloud" width="600">

***
# Setting up the sensor


Click on + Sensor to add a sensor.
In our example we are using a Sensor which is measuring the temperature and we will therefore call it "temperature". 

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_9.png" alt="Palamoa Cloud" width="600">

***


Click on the empty line Value and then on the green JSON value that you want to display. In our case it is the JSON value temperature.  

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_10.png" alt="Palamoa Cloud" width="600">

***


After you have done this the JSON Value should now be assigned to the sensor.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_11.png" alt="Palamoa Cloud" width="600">

***


In our example we have two sensors so we click on + Sensor again to add a second one. Deswegen klicken wir wieder auf Add Sensor um einen zweiten Sensor hinzuzufügen.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_12.png" alt="Palamoa Cloud" width="600">

***


This time we assign the JSON value for humidity to the sensor.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_13.png" alt="Palamoa Cloud" width="600">

***


You can add a Widget via Drag & Drop to show the Values.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_14.png" alt="Palamoa Cloud" width="600">

***


Once the widget is placed, you can still resize it.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_15.png" alt="Palamoa Cloud" width="600">

***


Connect the Sensor, you want to display, with the Widget simply via Drag & Drop again.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_16.png" alt="Palamoa Cloud" width="600">

***


The measured value from the sensor is then displayed in the widget.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_17.png" alt="Palamoa Cloud" width="600">

***



We repeat this process with the humidity sensor and connect it to a new widget.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_18.png" alt="Palamoa Cloud" width="600">

***


Now the temperature and humidity are displayed with the values the Raspberry Pi sends to Palamoa.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_19.png" alt="Palamoa Cloud" width="600">

***


You can add several widgets and connect the sensors to as many as you would like.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_20.png" alt="Palamoa Cloud" width="600">

***


If you have customized the interface according to your individual needs, you can go into presentation mode by clicking on Presentation in the upper right corner. This is particularly useful for displaying sensor values on larger screens.

<img src="http://sensors.egnite.de/wp-content/uploads/sites/4/2020/03/Palamoarpitutorial_21.png" alt="Palamoa Cloud" width="600">