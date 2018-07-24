## Description:
Bash script used for clearing log entries.

## File Dependencies:
* record-keeping/up_down_eth.csv
* record-keeping/up_down_wifi.csv
* record-keeping/log_file.txt

## Logical Flow:
Script has function clear_logs with argument $1, which is the file path of log to be cleared, and argument $2, which is the number of lines at the head of the file which aren't logs. The script calls the function for each log, and removes all log entries.