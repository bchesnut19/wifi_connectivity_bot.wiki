## Description:
Bash script used for calculating amount of time passed in minutes since Wifi originally went down.

## File Dependencies:
*record-keeping/up_down_wifi.csv

## Logical Flow:
Script grabs the last line of up_down_wifi.csv, and generates a date from recorded time, not including the second value to prevent issues with current time passing value during run. This date is then converted to seconds from epoch, and subtracted from the current seconds from epoch value. The difference is then divided by 60 to get the number of minutes that have passed. This value is then printed without a newline to allow for easy reading from other scripts.