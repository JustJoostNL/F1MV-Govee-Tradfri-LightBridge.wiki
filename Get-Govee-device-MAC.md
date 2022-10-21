# How to get Govee Device MAC

- Open this link: https://reqbin.com/esda6de0
- Click on "Headers"
- Where you see "key-here" put your Govee Developer API Key in there (make sure there is a space between "GOVEE-API-KEY:" and the key)
- Click the blue send button.
- At the right side, you wil get an output, look for "device": "MAC_ADRESS_HERE"
- Copy the MAC address and open config.properties
- Change govee.goveeDeviceMAC to the MAC address copied. (Eg: 5F:8E:D1:22:75:30)
- Save and close the file