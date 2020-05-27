# Websocket Summary Data

### New as of v0.0.3 of the plug-in

If you look closely at the debug output of this plug-in you may notice that the raw data received by websocket devices often includes a block of data titled "summary" that looks something like this:

    "summary": {
        "feels_like": 32.5,
        "heat_index": 32.5,
        "precip_accum_local_yesterday": 12.443083,
        "precip_accum_local_yesterday_final": 16.649724,
        "precip_analysis_type_yesterday": 1,
        "precip_total_1h": 0.0,
        "pressure_trend": "steady",
        "strike_count_3h": 0,
        "strike_last_dist": 42,
        "strike_last_epoch": 1590482339,
        "wind_chill": 28.9
    }

While this summary data can be useful, it is actually considered "unstable" by the WeatherFlow staff and could change at any time without notice. [This thread](https://community.weatherflow.com/t/new-fields-in-websocket-messages/3439) at the WeatherFlow community website includes the following statement from a member of the WeatherFlow staff:

> These summary fields have evolved over time to support our app requirements. We left them out of the documentation because we don’t consider them stable. They will likely go away after a while so I would not count on them!

As such, these fields are not directly supported by this WeatherFlow plugin. However that's not to say that you can't access these fields if you truly want to, it's just up to you to realize these could go away at any time without warning.

When such summary information is provided by WeatherFlow, these values are used to dynamically create and update Indigo variables. If you open the Indigo Variable List window you will see a new folder named "weatherflow" containing variables with all the summary data.

To avoid the possibility of duplicating variable names when multiple devices are used, all summary variables are defined using the WeatherFlow device ID as a prefix. This means, for example, that if your WeatherFlow device has an ID of `12345` then given the above summary data you should find variables automatically created named `12345_feels_like`, `12345_heat_index`, etc.

The WeatherFlow plug-in will never delete these variables, but will update existing ones and add new ones as they appear. This means that if the WeatherFlow team decides to stop sending a summary variable named `heat_index` then `12345_heat_index` will continue to exist as a variable but it will never be updated going forward. 