# Overview

Both the **Smart Weather Rapid Wind Websocket Device** and the **Smart Weather Rapid Wind UDP Device** expose the following states, which are based upon "rapid_wind" observations as defined in the WeatherFlow Smart Weather API. Values returned for each state may differ based on whether you make use of the Websocket or the UDP device. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) and the Weather Flow [community forum](https://community.weatherflow.com/) for more specific details on these observations.

The Rapid Wind device is associated with the WeatherSmart Sky and Tempest weather stations. When you define a Rapid Wind device you select either the Sky or Tempest station from which those events are generated.

## States

The display names of each state are listed below, along with the id of the state in parenthesis.

### Timestamp (timestamp)
This provides the epoch time (seconds since January 1, 1970, 00:00:00 UTC) of the most recent rapid wind observation.

### Formatted Date/Time (formatted_datetime)
The time of the most recent rapid wind observation formatted as defined in the Plugin configuration. 

### Wind Speed (wind_speed)
Wind speed in meters per second.

### Wind Direction (wind_direction)
Wind direction in degrees.

### Raw Observation Data (raw_obs)
This state is updated with a string containing the JSON of the complete observation obtained from either the Websocket or UDP. The exact format of the data will vary depending on the source of the data, firmware level of your device, etc. See the [API documentation](https://weatherflow.github.io/SmartWeather/api/) for more detailed information on what is provided in this data.

This state is updated only after the entire observation has been processed and all the above states have also been updated as a result of the current observation.