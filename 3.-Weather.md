![Weather Tab](https://github.com/DarraghLally/MobileApp2019/blob/master/src/assets/imgs/weather.PNG)

This tab is where weather is displayed to the user. I am using [OpenWeatherMap](https://openweathermap.org/api). They provide a free key for non commercial development applications. I am using a provider within my application to make the HTML call to my API, I am then able to call back information I find useful to display. Unfortunately OpenWeatherMap does not provide some data I would have made use of such as a Sea Area Forecast. I make a call using Geo-location plugin that gets back the devices current location in the form of GPS coordinates, which I then pass into my API call for the weather.

## Features  
**1. Current Location:** At top of screen. Data retrieved from API  
**2. Description:** Current weather description ie light rain etc  
**3. Temperature:** Current temp in both Celsius and Fahrenheit - Data from API in form of Kelvin, I wrote two methods to convert to both C & F.  
**4. Wind Speed:** Current wind speed in meters per second  
**5. Wind Direction:** Current wind direction. Data from API in form of degrees, I wrote a method to convert to a compass bearing ie North, South, East, West

### Code Examples

**Calling the weather:** Calling the weather and the information that I wanted to add to the application

![getMyWeather()](https://github.com/DarraghLally/MobileApp2019/blob/master/src/assets/imgs/getWeather.PNG)

***

**Converting Temps:** Call to API send back temperature in kelvin so I needed to add a function to convert to celsius and one for fahernheit while I'm at it

![Convert temp Functions](https://github.com/DarraghLally/MobileApp2019/blob/master/src/assets/imgs/convertTemp.PNG)

***

**Converting wind direction:** Call to API sends back wind direction in degrees, I wrote a function to convert the degree into a compass bearing

![getWindBearing()](https://github.com/DarraghLally/MobileApp2019/blob/master/src/assets/imgs/getWindBearing.PNG)