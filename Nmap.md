## Port scanning

nmap ***Target ip*** -p ***Port to scan***

nmap 10.0.17.96 -p 3389

scans port 3389 from 10.0.17.96

nmap 10.0.17.96 -p 1-3000

scans ports 1 through 3000 from 10.0.17.96

nmap 10.0.17.96 -p-

scans all ports possible

## Version Detection

nmap ***Target ip*** -sV

nmap 10.0.17.96 -sV -p 3389

Attempts to find the version of the service running on the targeted port

nmap 10.0.17.96 -A

Enables OS detection, version detection, script scanning and traceroute

## Misc commands

nmap ***Target ip*** -open

shows only open ports