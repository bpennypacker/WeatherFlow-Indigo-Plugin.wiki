# Overview

The *Tempest* is WeatherFlow's second generation smart weather station that combines the features of the separate AIR and SKY devices in their first generation smart weather station. Readings provided separately by the AIR and SKY devices are combined in the Tempest device.

Both the **Smart Weather Tempest Websocket Device** and the **Smart Weather Tempest UDP Device** expose the following states, which are based upon "Tempest" observations as defined in the WeatherFlow Smart Weather API. Values returned for each state may differ based on whether you make use of the Websocket or the UDP device. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) and the Weather Flow [community forum](https://community.weatherflow.com/) for more specific details on these observations.

The Tempest, like the first generation SKY device is also capable of generating "rapid wind" events, which can be retrieved by using the [[Smart Weather Rapid Wind Devices|Smart Weather Rapid Wind Devices]] for near-real-time access to wind speed and direction.

## States

The display names of each state are listed below, along with the id of the state in parenthesis.

### Timestamp (timestamp)
This provides the epoch time (seconds since January 1, 1970, 00:00:00 UTC) of the most recent sky observation.

### Formatted Date/Time (formatted_datetime)
The time of the most recent sky observation formatted as defined in the Plugin configuration. 

### Wind Lull (wind_lull)
[Wind Lull](http://glossary.ametsoc.org/wiki/Wind_lull) (minimum 3 second sample) in meters per second.

### Wind Average (wind_average)
Wind average in meters per second over the most recent observation period.

### Wind Gust (wind_gust)
Wind gust (minimum 3 second sample) in meters per second.

### Wind Direction (wind_direction)
Wind direction in degrees.

### Wind Sample Interval (wind_sample_interval)
Wind observation sample interval in seconds.

### Station Pressure (pressure)
Air pressure in millbars (MB)

### Air Temperature (temperature)
Temperature in degrees Celsius

### Relative Humidity (relative_humidity)
Percentage of relative humidity

### Illuminance (illuminance)
Illuminance in Lux

### UV (uv)
[Ultraviolet index](https://en.wikipedia.org/wiki/Ultraviolet_index).

### Solar Radiation (solar_radiation)
Solar radiation in W/m^2

### Precipitation Accumulated (precipitation)
Precipitation accumulation in mm

### Precipitation Type (precipitation_type)
Type of precipitation, one of 'None', 'Rain', 'Hail', 'Rain/Hail mix', or 'Unknown'.

### Lightning Strike Average Distance (lightning_strike_average_distance)
Average Distance in kilometers of recent lighting strikes

### Lightning Strike Count (lightning_strike_count)
Total number of recent lightning strikes

### Battery Volts (battery)
Current battery voltage of the Tempest device

### Report Interval (report_interval)
Time since last report in minutes

### Mode (mode)
Indicates if the device is offline or online. The WeatherFlow websocket will send an offline event when it has not received any data from your device after a period of time, such as if the battery has died.
(Websocket only)

### Raw Observation Data (raw_obs)
This state is updated with a string containing the JSON of the complete notification obtained from either the Websocket or UDP. The exact format of the data will vary depending on the source of the data, firmware level of your device, etc. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) for more detailed information on what is provided in this data, as well as [[this page|Websocket summary data]] on accessing the summary data that may appear in observations.

This state is updated only after the entire observation has been processed and all the above states have also been updated as a result of the current observation.

## Additional Precipitation States

### Time of last precipitation (last_precip)
This provides the epoch time (seconds since January 1, 1970, 00:00:00 UTC) of the most recent rain event received. ("evt_precip" in the WeatherFlow API)

### Formatted Date/Time of last precipitation (last_precip_formatted)
The time of the most recent rain event formatted as defined in the Plugin configuration. 

### Raw Precipitation Data (raw_precip)
This state contains the JSON of the complete "evt_precip" event that was received.

## Additional Lightning States

### Time of last lightning strike (last_strike)
This provides the epoch time (seconds since January 1, 1970, 00:00:00 UTC) of the most recent lightning event received. ("evt_strike" in the WeatherFlow API)

### Formatted Date/Time of last lightning strike (last_srike_formatted)
The time of the most recent lightning event formatted as defined in the Plugin configuration. 

### Distance to last lightning strike (strike_distance)
Distance in kilometers to the last lightning strike.

### Energy of last lightning strike (strike_energy)
Energy released by the last lightning strike.

### Raw lightning strike data (raw_strike)
This state contains the JSON of the complete "evt_strike" event that was received.