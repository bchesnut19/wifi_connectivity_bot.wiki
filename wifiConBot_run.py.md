# wifiConBot_run.py:

## Description:
wifiConBot_run.py serves as the primary run script
for the wifi connectivity bot. This script is where
the handling of the status of the network interfaces
occurs.

## Imported libraries: socket, fcntl, struct,
os, subprocess, and from time->localtime and srtftime.

## Global Variables:
Global variables defined include the file paths for 
the various logfiles written to, along with names of
interfaces and wifi network name. Paths for helper
bash scripts are also defined, along with the twitter
handle that is targeted when extensive downtime occurs.

## Logical Flow:
Script begins with calling the function: 
"wifi_restart_check(). This function checks the
recorded status of the wifi interface from the last
run, using the bash script "shell-helper/check_conn"
with args for wifi and down. This is used to deter-
mine if the wifi interface was determined to be down
as of the last run of the main script. If this func
returns true, the wifi interface is restarted in
order to attempt to restablish connectivity.

	Next, the script calls the function
"check_connectivity_status(etherBool,connectedBool)".
Within this function, it attempts to connect to
assorted websites in order to establish if the net-
work interfaces are up or down. This is done through 
the use of "check_site_helper(hardware,site)". Upon
the completed test of connectivity, the status of the
interface is written to its respective CSV file using
"check_conn_helper(etherBool,connectedBool)". This
status is only recorded if the last recorded status in
its CSV file does not match current network status.
	Finally, if the wifi connection is determined
to be down by the check_connectivity_status call, the
"tweet_handler()" function is called. This script uses
the bash scripts "shell-helpers/return_last_date" and 
"shell-helpers/calculate_minutes" in order to determine
the string that will be tweeted using the 
"tweet_script.py" script.

	Throughout the course of the script run, it
writes information of intrest to its logfile in
"record-keeping/log_file.txt". Information recorded
here includes any website connections that failed,
along with whether an interface was determined to be
down, and whether the script sent out a tweet. Log ent-
ries are recorded with local timestamps.

	The secondary Python script is tweet_script.py,
which is the script from which the actual tweet is
sent out using the twitter-api library for Python.
tweet_script.py accepts the string to be tweeted as
an argument, and reads API keys from the config file. 