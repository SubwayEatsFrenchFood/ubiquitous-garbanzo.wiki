## Network

Manage your network interfaces and edit your firewall with the ease of a GUI 

**Package**: cockpit-networkmanager 

If the network application is installed you will see a tab named “Networking” in your host overview. The networking tab displays the outgoing and incoming network traffic, along with giving you the ability to add and configure server interfaces with the options to add bonds, bridges, and VLANs. This page will also display interfaces that are unmanaged by Cockpit. As with the storage tab, this screen also displays logs generated related to the server’s network activity. If your server has an active firewall you will also be able to manage the firewall from this screen adding new zones and services through your firewall.

## Storage
Manage server storage

**package**: cockpit-storaged

When installed the storage tab displays information related to your server’s storage capabilities. The top of the storage screen shows the read and write speed displayed in KiB/s. Under those graphs is a table showing all the active Filesystems on your server with the Name, Mount Point, and the Size of the filesystem. In this tab, you can also find logs dedicated to the storage systems. On the right side of the screen, there is the option to create RAID Devices. You can create RAID devices using multiple RAID schemes being; 0, 1, 4, 5, 6, and 10.

## Software Updates

Apply system updates

**Package**: cockpit-packagekit

This Application will check for any updates your system has pending. If you’re using an Ubuntu this tab may display “Cannot refresh cache whilst offline” I have an article written up about how to fix this located here [[Ubuntu software update error]]

## Virtual machines

Create, run, and manage virtual machines in your browser.

**Package:** cockpit-machines

## SELinux

**Package:** cockpit-selinux

## Kernel Dump

**Package**: cockpit-kdump

## Certificate Management

**Package**: cockpit-certificates

## Diagnostic Reports

Collect system configuration and diagnostic information from systems, to help with diagnosing problems.

**Package:** cockpit-sosreport

