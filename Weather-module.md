# Weather module
***
***
***
> -> located in /src/modules/weather.py

![Weather commands list](https://github.com/caidol/SUB_Mecha/blob/main/assets/images/weathercommands.png)

***
## About
***

The weather module consists of all the methods for receiving weather/forecast information. Weather information is received from the OWM API website to receive up to date and accurate information. Similar to the polls module, the weather module uses the ConversationHandler to provide a conversation back and forth, and receiving information from the user to query the API and return the desired information.

When a location has the same city name in more than one location then all the potential city locations will be queried and sent to the user as inline keyboard buttons. Once the desired location is selected then it is sent to the user so they can receive information only for that location.

Instead of only a current forecast, a day forecast and 3-hour period forecast can be sent for locations with the number of days or 3-hour periods provided between a range of values.

***
## Commands explanation:
***

### `[currentforecast]`

The `/currentforecast` command will return the current weather for a location. The user will run the command by itself and then provide the location as an argument in the conversation. If the location name exists in more than one place then a range of buttons containing all the available locations on the API will be sent to the user. When the current weather is sent then it will send the `status/temp/min_temp/max_temp/humidity/wind_speed`. The current status can sometimes send an emoji which is mapped to a specific status.

***

### `[dayforecast[n]]`

The `/dayforecast[n]` command will provide a daily forecast for the location for the next [n] days. It's important to note that the [n] integer must be supplied right after dayforecast and can be from the range of [1-5]. For example you can write the `/dayforecast1` or `/dayforecast4` etc. The output of the dayforecast is in the format of `avg_temp/min_temp/max_temp/avg_humidity/avg_wind_speed`. 

***

### `[hourforecast[n]]`

The `/hourforecast[n]]` command will provide an hourly forecast for the location for the next [n] 3-hour periods. It's important to note that the [n] integer must be supplied right after `/hourforecast` and can be from the range of [1-8]. For example you can write the `/hourforecast3` or `/hourforecast6` etc. The output of `/hourforecast` is in the format of `avg_temp/min_temp/max_temp/avg_humidity/avg_wind_speed`.