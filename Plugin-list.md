# List of plugins in `Available Plugins/`
## 1WifiStatus.py by [RaddedMC](https://github.com/RaddedMC) [1x1]
![Screenshot of 1WifiStatus plugin -- 3/4 bars of Wi-Fi signal](https://i.imgur.com/dSlEzEe.png)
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

## ChromecastList.py by [Raminh05](https://github.com/raminh05), [RaddedMC](https://github.com/RaddedMC) [4x0-4]
![Screenshot of ChromecastList plugin -- Descriptive info of what 2 devices are doing](https://i.imgur.com/W0u02zF.png)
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

## COVIDTrends.py by [Raminh05](https://github.com/raminh05) [4x1]
![Screenshot of COVIDTrends plugin -- There are 3 less new cases in Ontario!](https://i.imgur.com/lLQ30Ui.png)
### Description:
Using similar backends to `NewCovidCasesMLHU` and `NewCovidCasesOntario`, this plugin will tell you the increase or decrease in new COVID-19 cases in Ontario, Canada and London, Ontario, Canada. This plugin is capable of only generating a Card every 10 minutes, if enabled.
### Dependencies:
`pip install Pillow termcolor datetime requests`
### Setup:
* Copy this plugin and the `COVID-Trends-Icons` folder into your Plugins/ directory
* Specify `True` or `False` (case matters!) on line 12 to enable or disable the time intervals feature of this plugin.

## Forecast.py by [Raminh05](https://github.com/raminh05) [4x5]
![Screenshot of Forecast plugin -- Detailed report of Toronto, Ontario's weather forecast](https://i.imgur.com/1zMk5vO.png)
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
### Developer info:
This plugin was made using the ObjectGroups template.

## NewCovidCasesMLHU.py by [Raminh05](https://github.com/raminh05) [2x2]
![Screenshot of NewCovidCasesMLHU plugin -- There are 15 new cases in London, Ontario!](https://i.imgur.com/tgi5sKX.png)
### Description:
Using similar backends to `COVIDTrends` and `NewCovidCasesOntario`, this plugin will tell you how many new COVID-19 cases are in the London, Ontario area.
### Dependencies:
`pip install requests`
### Setup:
* Copy this plugin into your Plugins/ directory
* That's it!
### Developer info:
This plugin was made using the SingleNumber template.

## NewCovidCasesOntario.py by [Raminh05](https://github.com/raminh05) [2x2]
![Screenshot of NewCovidCasesOntario plugin -- There are 510 new cases in Ontario!](https://i.imgur.com/piNQNk7.png)
### Description:
Using similar backends to `COVIDTrends` and `NewCovidCasesMLHU`, this plugin will tell you how many new COVID-19 cases are in the London, Ontario area.
### Dependencies:
`pip install requests`
### Setup:
* Copy this plugin into your Plugins/ directory
* That's it!
### Developer info:
This plugin was made using the SingleNumber template.

## NmapDevices.py by [RaddedMC](https://github.com/raddedmc) [4x2-6]
### Description:
Uses [nmap](https://nmap.org/) to scan for devices on your network and displays their Local IP address, Hostname (if applicable) and device vendor (if applicable). Works on any network that allows devices to communicate to one another!
### Dependencies:
`pip install python-nmap`
### Setup:
* Copy this plugin into your Plugins/ directory
* Make sure that nmap is installed in your machine (https://nmap.org)
* That's it!
### Developer info:
This plugin was made using the ObjectGroups template.

## Philips Hue.py by [RaddedMC](https://github.com/raddedmc) [4x0-4]
![Screenshot of Philips Hue plugin -- A detailed description of RaddedMC's Smart Lighting system](https://i.imgur.com/VriuRNY.png)
### Notice:
This plugin has not yet been tested on RGB lights as no one on the SmartFrame team owns RGB Philips Hue lights. Let us know how this plugin works for you on our [Discord](https://discord.gg/9Ms4bFw)!
### Description:
Displays the state of your Philips Hue lighting system. Organizes lights by room and indicates how many lights are on, what room they're in, and how bright they are. This plugin will also indicate if a light is offline.
### Dependencies:
`pip install phue`
### Setup:
* Copy this plugin and the `Philips Hue` folder into your Plugins/ directory
* Enter the IP address of your Philips Hue bridge on line 11. The IP of my bridge is entered as an example.
     * To find the IP address of your Philips Hue bridge, use your router's web GUI or on Windows: go to file manager/Network
* Pair your Bridge to your SmartFrame device by pressing the link button BEFORE running SmartFrame. This only needs to be done once.
### Developer info:
This plugin was made using the ObjectGroups template.

## SCPPhoto.py by [RaddedMC](https://github.com/raddedmc) [2x2, 4x2, 4x4]
### Description:
Uses SFTP to grab a random photo from a networked file server and displays it on your SmartFrame.
### Dependencies:
`pip install paramiko`
### Setup:
* Copy this plugin into your Plugins/ directory
* Enter the following information into the variables on line 13 and below:
     * `sshIP`: The local IP address of your server
     * `sshUsername`: The username you wish to use to log into that server
     * `sshPWD`: That user's password
          * Note: This password will be stored **in plain text**! I highly recommend creating a special user that has read-only access to ONLY the specific folder you want to view. I am aware that storing passwords and API keys in plain text is stupid. Let me know if you want a more secure option and I'll build one!
     * `sshPath`: The file path on the server that you want to grab photos from
          * Note: You don't need to escape spaces as the code will handle that on its own. If you don't understand what this means, ignore this message.