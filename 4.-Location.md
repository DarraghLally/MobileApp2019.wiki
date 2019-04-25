![Location Tab](https://github.com/DarraghLally/MobileApp2019/blob/master/src/assets/imgs/location.PNG)

This tab is where I display the devices current GPS coords and DMS also the last known GPS coords. Using Geo-location plugin I make a call and get back the current location in the form of GPS coords which I then convert into Degrees, Minutes and Seconds so the user can reference a map.

## Features

**1. Current Latitude:** Taken in as GPS coordinates and displayed in both GPS and DMS (Degrees, Minutes, Seconds, Compass heading) forms.

**2. Current Longitude:** Taken in as GPS coordinates and displayed in both GPS and DMS (Degrees, Minutes, Seconds, Compass heading) forms. 

**3. Last Known GPS:** Displays the last know GPS coordinates which is auto saved each time the tab is opened

### Code Example:

**Converting GPS to DMS:** This is just a snippet, converting GPS latitude to Degrees, minutes and seconds latitude  

![convertCoords()](https://github.com/DarraghLally/MobileApp2019/blob/master/src/assets/imgs/convertLat.PNG) 