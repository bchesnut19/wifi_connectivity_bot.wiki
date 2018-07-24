# twitter_script.py
## Description:
Used for the actual tweeting functionality. Accepts a string that will be tweeted as an argument.

## Imported libraries:
twitter, sys, subprocess

## Logical Flow:
Script begins with creating the tweet variable which reads from argv[1]. Next the script reads in the Twitter API keys using the "config/config_reader" bash helper script. It then generates the twitter.Api object which it then uses to send the tweet.