# Vyos
VyOS configuration is very similar to Cisco.  Changes are made to the running configuration by entering “configure” mode.  These changes are applied to the running configuration via “commit”.  The changes persist after reload only if you “save” them.  You leave configuration mode via the “exit” command.

## Host name configuration
* Configure
* Set system host-name *desired name*
* Commit
* Save
* Exit

## User creation
* set system login user spencer
* set system login user spencer level admin

## Password change
* Configure
* Set system login user [username] authentication plaintext-password [password]
* Commit
* Save

## Checking and deleting interfaces
* Show interfaces
* Delete interfaces ethernet *eth0* address dhcp
* Commit 
* Save

## Setting interface description
* configure
* set interfaces ethernet *eth0* description [description]
* commit
* save
* exit

## Setting interface IP
* configure
* Set interfaces ethernet *eth0* address [ipaddress/mask]
* commit 
* Save

## Setting Gateway and DNS
* configure
* Set protocols static route 0.0.0.0/0 next-hop [firewall ip]
* Set system name-server [firewall ip]
* Commit
* Save

## Configuring NAT
* configure
* set nat source rule 10 description “NAT FROM DMZ to WAN”
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade
* commit
* save

## Configuring DNS Forwarding
* set service dns forwarding listen-address 172.16.50.2
* set service dns forwarding allow-from 172.16.50.0/29
* set service dns forwarding system
* Commit 
* save
