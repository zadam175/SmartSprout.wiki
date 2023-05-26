# Welcome to the SmartSprout wiki!
This is my project for SIT210 Embedded Systems, Trimester 1, 2023. 

The following are the steps to take to set-up this project yourself. I'll first go through the wiring of all the sensors and microcontrollers, talk through the Raspberry Pi script, and then the creation of the Flask app and deploying of the website. 

## Hardware required
The following is all the bits and pieces I needed to implement this project:
* Raspberry Pi 4B 
* Argon Particle
* DHT11 Sensor 
* Soil Moisture Sensor
* Light Sensor 
* NoIR Raspberry Pi Camera Module 
* 5V Relay Module 
* 3-6V Submergible Pump 
* 5V External Power Supply
* MCP3008 ADC
* Clear Water Tubing 
* Water Reservoir
* Plant 
* Heat Shrink Wrap
* Bread board 
* Lots and Lots of Jumper Wires

### Wiring Diagram 
Below is a wiring diagram for all the parts:

![wiring_diagram](https://github.com/zadam175/SmartSprout/assets/127597352/939a56b1-b382-47d2-82c2-a9dd25d07bb3)

## Software and Systems
There were a couple of systems integrated together to allow this project to work:

* Raspberry Pi
> The Raspberry Pi's main purpose was to collect all the data from the sensors. From the Pi, the project.py script should be running to allow the sensing of the data and taking photos with the camera module. This would be run from the terminal using "sudo python <script name.py>" from the directory the script is stored in. You would have to amend the URLs within the script to point to your local machine (especially for testing before deploying the website or if you don't want to deploy a website) - if it is connected to the same network or a domain you own if you have already deployed a website. 

* Argon 
> The Argon's main purpose was to receive and transmit data. It should receive data from the Pi through a serial connection and then publish the sensor data to Particle Cloud. However, this does not include the photos, as the photos are sent directly to the Flask app using routes. In the Particle IDE, the argon firmware should be added and flashed to the device.

* Flask app + associated HTML, CSS and Image files
> The IDE I utilised was VSCode. The project folder should be loaded into VSCode, and folder integrity should be maintained. You can test and amend this code for your own liking and test the Flask app locally. The folder should look like this:
>* Project folder (Smart Sprout)
>>* app.py
>>* requirements.txt
>>* static
>>>* css
>>>>* Home.css
>>>>* My-Stats.css
>>>>* nicepage.css
>>>* images
>>>>* any images you wish to use, or use the image folder in the code repository 
>>* templates
>>>* Home.html
>>>* My-Stats.html
>>>* index.html

* Azure App Service
> Azure was used to deploy the web application through using Azure App Service. The tutorial I used to do this was: 

> https://learn.microsoft.com/en-us/azure/app-service/quickstart-python?tabs=flask%2Cwindows%2Cazure-cli%2Cvscode-deploy%2Cdeploy-instructions-azportal%2Cterminal-bash%2Cdeploy-instructions-zip-azcli

> As shown above, There are many ways to do it, and it is up to personal preference. I personally utilised the VSCode Azure extension to deploy the web app from VSCode. If you want to use your domain, you must purchase one, add the domain to the web app, and then update DNS records from your domain provider. Otherwise, the default can also be used. The requirements.txt file is used for this deployment. 

* Particle Cloud
> Once the Argon firmware has been flashed, you should be able to see the events in the log being published in the console. You can now use the in-built integrations within the Console. I utilised a webhook to send the data to the Flask app, which will dynamically update the pages. Then I integrated my Azure IoT Hub, which I'll discuss in more detail below. 

* Azure IoT Hub 
> Under the same resource in Azure that I used for the web app, I created an IoT Hub following the steps that the Particle Cloud integration outlines. This allows for monitoring of the system but also provides a gateway to take advantage of Azure's services. This could be setting up an Azure Machine Learning workspace, a PowerBI dashboard, or creating a logic app to react to particular triggers. 

## Physical Set-up pictures 
This is how I had my project set up physically: 

![MicrosoftTeams-image (4)](https://github.com/zadam175/SmartSprout/assets/127597352/6439e56a-d9db-427e-910f-b3a06915a9c5)
![MicrosoftTeams-image (3)](https://github.com/zadam175/SmartSprout/assets/127597352/05d1a6e9-3f5b-433f-9c83-f036a402dc36)
![MicrosoftTeams-image (2)](https://github.com/zadam175/SmartSprout/assets/127597352/dfe8e401-f0e1-4681-856c-2ea81087463a)

Once you have deployed everything, and you dont change much with the HTML/CSS, it should look something like this: 

![screenshot web1](https://github.com/zadam175/SmartSprout/assets/127597352/752b00ae-7d66-49cd-8e32-f3a541809d44)
![screenshot web2](https://github.com/zadam175/SmartSprout/assets/127597352/9a166aaf-03a4-4ee8-9ba9-6c209ff1e0db)
![screenshot web3](https://github.com/zadam175/SmartSprout/assets/127597352/0f98a3e7-e370-4392-b7c2-f452f0b1143a)
