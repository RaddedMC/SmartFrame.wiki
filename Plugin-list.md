# List of plugins in `Available Plugins/`
## 1WifiStatus.py by [RaddedMC](https://github.com/RaddedMC)
### Description:
This plugin will determine your wifi signal strength and display it in a 1x1 card with an icon. Pretty simple!
### Dependencies:
`pip install Pillow termcolor pywifi comtypes access_points`
1WifiStatus Icons folder in Plugins/ directory
### Setup:
* Copy the plugin and '1WifiStatus Icons' folder into your Plugins/ directory
* Run the plugin with your terminal
* If you get a `No wifi!` error and actually have wifi, change the `interfaceoverride` value on line 22 of the Python file.
### Extra info:
As this is a 1x1 plugin, it could show up in the top right corner of your time bar. If your time text is cut off, make sure to adjust the scale value in `config.cfg`.

## ChromecastList.py by [Raminh05](https://github.com/raminh05), [RaddedMC](https://github.com/RaddedMC)
### Notice:
This plugin is still quite experimental. There are some issues with the `pychromecast` library that we haven't yet optimized for. If SmartFrame crashes or takes longer than usual to generate an image, this plugin is most likely the culprit.
### Description:
This plugin scans your network for Google Cast capable devices (Chromecast, Google/Nest Home, Devices with Chromecast built-in, etc.) and if they are playing something -- the plugin will display play state info (app name, song name, playing/paused state, etc.)
### Dependencies:
`pip install Pillow termcolor pychromecast`
### Setup:
* Copy the plugin and `Chromecast Icons` folder into your Plugins/ directory
### Developer info:
This plugin was made using the ObjectGroups template.

## COVIDTrends.py by [Raminh05](https://github.com/raminh05)
### Description:
Using similar backends to `NewCovidCasesMLHU` and `NewCovidCasesOntario`, this plugin will tell you the increase or decrease in new COVID-19 cases in Ontario, Canada and London, Ontario, Canada. This plugin is capable of only generating a Card every 10 minutes, if enabled.
### Dependencies:
`pip install Pillow termcolor datetime requests`
### Setup:
* Copy this plugin and the `COVID-Trends-Icons` folder into your Plugins/ directory
* Specify `True` or `False` (case matters!) on line 12 to enable or disable the time intervals feature of this plugin.

## Forecast.py by [Raminh05](https://github.com/raminh05)
### Notice:
This plugin does have known bugs.
### Description:
This plugin will grab daily weather forecast information from the OpenWeatherMap API.
It also uses Mapbox to generate a map background.
This is a large plugin and may not fit on shorter/smaller displays.
### Dependencies:
`pip install wget requests`
### Setup:
* Copy this plugin and the `Forecast-Icons` folder into your Plugins/ directory.
* Replace the API keys if you are able to. This will save API requests to Raminh05's personal account and prevent you losing access to your forecast plugin.
* Fill in the `city_name`, `country`, and `unit` variables with your perferred information.
     * Enter your city's name in `city_name`. If there are multiple cities with the same name, specifying your country or region (state/province) may help.
     * Enter your country's ISO Alpha-2 code into `county`. Ex, "CA" for Canada.
     * Change `unit` to "imperial" if you're built different.