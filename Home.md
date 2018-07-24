# Information of Interest:

## Requirements:
* Linux System with Wifi and Ethernet Interfaces
* Python
* twitter-api library for python

## Initial Setup:
#### Setup Requirements:
Within Linux, the default settings do not support
multiple internet connections simultaneously. So in
order for the script to run, kernel variables need to
be changed, which can be done through the use of the
"initial-setup/kernel_network_config" shell script.
This script only needs to be run once, and then it
will trigger a system reboot, applying var changes.
	 Setting up of Twitter API keys and Twitter
target, along with wifi and ethernet name values is
set within config/config_file.txt

### To begin using bot:
Enter crontab using "crontab -e" as root. Enter the
following line:

`*/1 * * * * cd /SCRIPT/DIR/ && ./wifiConnBot_run.py`

Script will run every minute in correct directory.

## Code Logic:
### Python:
[wifiConBot_run.py](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/wifiConBot_run.py)

[tweet_script.py](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/twitter_script.py)
### Bash:
[config_reader](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/config_reader)

[kernel_network_config](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/kernel_network_config)

[calculate_minutes](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/calculate_minutes)

[clear_logs](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/clear_logs)

[interface_csv_status](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/interface_csv_status)

[return_last_date](https://github.com/bchesnut19/wifi_connectivity_bot/wiki/return_last_date)
