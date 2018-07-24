## Description:
Bash script used for setting required kernel variables that script needs to run.

## Logical Flow:
Script creates or appends to "/etc/sysctl.d/net.conf" the following options:
* `net.ipv4.conf.all.arp_filter=1`
* `net.ipv4.conf.all.rp_filter=2`
* `net.ipv4.conf.all.arp_announce=1`
* `net.ipv4.conf.all.arp_ignore=1`
Then reboots system to apply kernel options.