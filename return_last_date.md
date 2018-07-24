## Description:
Bash script that converts the last timestamp of the wifi.csv file into a readable date.

## File Dependencies:
record-keeping/up_down_wifi.csv

## Logical Flow:
Script grabs last line of up_down_wifi. Then grabs the corresponding field values and places them in variables. These variables are then formatted to be in a human readable date, formatted as "hour:minute:second, month-day-year". This value is then printed with no new line to allow for easy parsing by other scripts.