# Overview

Both the **Smart Weather Sky Websocket Device** and the **Smart Weather Sky UDP Device** expose the following states, which are based upon "sky" observations as defined in the WeatherFlow Smart Weather API. Values returned for each state may differ based on whether you make use of the Websocket or the UDP device. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) and the Weather Flow [community forum](https://community.weatherflow.com/) for more specific details on these observations.

## States

The display names of each state are listed below, along with the id of the state in parenthesis.

### Timestamp (timestamp)
This provides the epoch time (seconds since January 1, 1970, 00:00:00 UTC) of the most recent sky observation.

### Formatted Date/Time (formatted_datetime)
The time of the most recent sky observation formatted as defined in the Plugin configuration. 

### Illuminance (illuminance)
Illuminance in Lux

### UV (uv)
[Ultraviolet index](https://en.wikipedia.org/wiki/Ultraviolet_index).

### Rain Accumulated (rain_accumulated)
Accumulated rain in millimeters during the most recent observation period.

### Wind Lull (wind_lull)
[Wind Lull](http://glossary.ametsoc.org/wiki/Wind_lull) (minimum 3 second sample) in meters per second.

### Wind Average (wind_average)
Wind average in meters per second over the most recent observation period.

### Wind Gust (wind_gust)
Wind gust (minimum 3 second sample) in meters per second.

### Wind Direction (wind_direction)
Wind direction in degrees.

### Battery Volts (battery)
Current battery voltage of the AIR device

### Report Interval (report_interval)
Time since last report in minutes

### Solar Radiation (solar_radiation)
Solar radiation in W/m^2

### Local Daily Rain Accumulation (daily_rain_accumulation)
Daily rain accumulation in mm

### Precipitation Type (precipitation_type)
Type of precipitation, one of 'None', 'Rain', 'Hail', 'Rain/Hail mix', or 'Unknown'.

### Wind Sample Interval (wind_sample_interval)
Wind observation sample interval in seconds.

### Rain Accumulated Final (rain_accumulated_final)
Final amount of accumulated rain, in millimeters.
(Websocket Only)

### Daily Rain Accumulation Final (daily_rain_accumulation_final)
Daily rain accumulation, in millimeters.
(Websocket Only)

### Precipitation Analysis Type (precipitation_analysis_type)
One of "None", "Rain Check with user display on", or "Rain Check with user display off".
(Websocket only)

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