# First time configuration

Download the latest release from the GitHub [releases page](https://github.com/koningcool/F1MV-Govee-Tradfri-LightBridge/releases)

Unzip and place the folder somewhere on your system.

Open the config.properties file with a text editor

Then change the following things: 
- Change the ikea.gatewayIP to the IP of your Tradfri Gateway (Eg: 192.168.1.100)
- Change the ikea.gatewaySecurityCode to to security code of your Tradfri Gateway (this security code can be found on the bottom of the Tradfri Gateway)
- Change the govee.goveeAPIKey to your Govee Developer API Key (To get an API key you need to install the 'Govee Home' app on your mobile and go to the user tab, click on the gear icon in the top right and click "Apply for API key". Usually you get your key within seconds by mail.

Save and close the file and run start.bat, now it will gather these things automatically:
- ikea.gatewayIdentity
- ikea.gatewayKey

