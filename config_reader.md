## Description:
Bash script used for reading in the variables from "config/config_file.txt"

## File Dependencies:
config/config_file.txt

## Input Arguments:
* `1`: prints the Wifi interface name
* `2`: prints the Wifi network name
* `3`: prints the ethernet interface name
* `4`: prints the Twitter handle which is tweeted at when there is long term Wifi outages.
* `5`: prints the Twitter API Customer Key
* `6`: prints the Twitter API Consumer Secret
* `7`: prints the Twitter API Access Token Key
* `8`: prints the Twitter API Access Token Secret

## Logical Flow:
Script accepts an argument for which item from the config file to print. Prints with no newline at the end, so its output can be read easily by a python script.