The NOAA weather node server has the following user configuration
parameters:

- Station : The NOAA weather station identifier, typically an airport code. Go to https://forecast.weather.gov/xml/current_obs/ to look up the station for your area.

For optional weather alerts, configure the Alert location to your latitude and longitude using decimal degrees in the format: lat,long. For example 38.678,-121.083
- Alert location : Your latitude,longitude

** The parameter "Alert zone/county code" has been deprecated but will still work if you know your zone or county code. 

The shortPoll configuration option specifies how often to poll NOAA for current conditions, in seconds.

The longPoll configuration option specifies how often to poll for alerts, in seconds.
