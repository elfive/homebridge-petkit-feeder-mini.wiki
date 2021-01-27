## How to capture http netflow
* using Quantumult X

1. Goto Quantumult X settings page, turn on HTTP Debug function, make sure Quantumult X runs in background.

![](https://github.com/elfive/homebridge-petkit-feeder-mini/blob/wiki/Quantumult%20X/3.JPG)

2. Launch Petkit App, click your petkit feeder device and then click settings icon on the top right corner. 
3. Exit Petkit App, goto Quantumult X settings page, turn off HTTP Debug function.

![](https://github.com/elfive/homebridge-petkit-feeder-mini/blob/wiki/Quantumult%20X/4.JPG)

4. Goto records page, you will find petkit http debug records, find the one request url ends with "discovery/device_roster".

    _note: if you're unable to find this request, please make sure your Petkit App is not running in background and start from step 1 again._

![](https://github.com/elfive/homebridge-petkit-feeder-mini/blob/wiki/Quantumult%20X/5.JPG)

5. In the http request dsetail page, you will find your own X-Session value and other request headers.

    _It's recommend that you enter all your headers in the plugin setting(Except Host)_

![](https://github.com/elfive/homebridge-petkit-feeder-mini/blob/wiki/Quantumult%20X/6.JPG)

6. Scroll down, click JSON Viewer, you'll able to retrieve all the device information of your device, include deviceId and deviceType.
    - deviceID locate at: result->devices->data->id, which should be a 6-digits number.
    - deviceType locate at: result->devices->data->type, for Petkit feeder mini, it's `FeederMini`.