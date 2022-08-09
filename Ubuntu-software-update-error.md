If you’re using cockpit to manage an Ubuntu server you may encounter an issue using the software updates tab like what is seen below. This is due to Ubuntu versions passed 17.10 changing from using _network-manager_ to now using _netplan.io_ which cockpit does not support. This issue can be easily fixed by changing a configuration file.
![Ubuntu update issue](https://user-images.githubusercontent.com/54682406/183772860-67c32825-b0fa-4dff-9b79-af2a2b141f41.png)

In your Ubuntu terminal either through cockpit or on the server itself navigate to the /etc/netplan directory. If you then run the command “ls” you should see a file titled “00-installer-config.yaml”. Use any text editor to open this file and under the “network:” line add “renderer: NetworkManger” your config.yaml file should now look something like the one seen below.

![Ubuntuyamlnetworkmanageradd](https://user-images.githubusercontent.com/54682406/183772979-8a5c12af-f5a3-4bf3-8d2e-0d71140c6de6.png)

After the renderer line is added then save and exit the file and run the command “sudo netplan try” when the configuration is accepted simply reload your cockpit interface. If you go to your Networking tab you may notice some changes. Your interfaces may have moved from “Unmanaged interfaces”  to just the plain “interfaces” line. This is due to changing the renderer to NetworkManager and now grants you the ability to edit and configure the interface through cockpit. Checking back in the Software update tab you should now see a screen telling you your system is up to date or if there are any pending updates.
![Ubuntu update up to date](https://user-images.githubusercontent.com/54682406/183773018-8871a277-faef-44b4-885c-9870fc85e537.png)

