## Description:
Bash script used for checking the interface status last recorded in csv files, and returning whether it matches current status.

## File Dependencies:
* record-keeping/up_down_eth.csv
* record-keeping/up_down_wifi.csv

## Input Arguments:
* = connectedBool, can be 0 or 1, 0 indicating connected, 1 indicating no connection
* = ethernetBool, can be 0 or 1, 0 indicating ethernet, 1 indicating wifi

## Logical Flow:
Script accepts argument for whether checking if interface is connected or not and an argument indicating whether it looks in ethernet csv file or wifi csv file. The script grabs the first field of the last line of the respective file, and determines if it is consistent with the current status of the interface. If it is consistent, it prints 0 with no new line to allow for easy parsing; if not, prints 1 with no new line.