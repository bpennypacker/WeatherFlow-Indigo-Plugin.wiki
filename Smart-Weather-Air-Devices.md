# Overview

Both the **Smart Weather Air Websocket Device** and the **Smart Weather Air UDP Device** expose the following states, which are based upon "air" observations as defined in the WeatherFlow Smart Weather API. Values returned for each state may differ based on whether you make use of the Websocket or the UDP device. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) and the Weather Flow [community forum](https://community.weatherflow.com/) for more specific details on these observations.

## States

The display names of each state are listed below, along with the id of the state in parenthesis.

### Timestamp (timestamp)
This provides the epoch time (seconds since January 1, 1970, 00:00:00 UTC) of the most recent air observation.

### Formatted Date/Time (formatted_datetime)
The time of the most recent air observation formatted as defined in the Plugin configuration. 

### Station Pressure (pressure)
Air pressure in millbars (MB)

### Air Temperature (temperature)
Temperature in degrees Celsius

### Relative Humidity (relative_humidity)
Percentage of relative humidity

### Lightning Strike Count (lightning_strike_count)
Number of lighting strikes during the last observation period (see Report Interval).

### Lightning Strike Average Distance (lightning_strike_average_distance)
Average distance in kilometers of the last reported strikes

### Battery Volts (battery)
Current battery voltage of the AIR device

### Report Interval (report_interval)
Time since last report in minutes

### Mode (mode)
Indicates if the device is offline or online. The WeatherFlow websocket will send an offline event when it has not received any data from your device after a period of time, such as if the battery has died.
(Websocket only)

### Raw Observation Data (raw_obs)
This state is updated with a string containing the JSON of the complete notification obtained from either the Websocket or UDP. The exact format of the data will vary depending on the source of the data, firmware level of your device, etc. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) for more detailed information on what is provided in this data, as well as [[this page|Websocket summary data]] on accessing the summary data that may appear in observations.

This state is updated only after the entire observation has been processed and all the above states have also been updated as a result of the current observation.
