# Managing multiple servers
One of the most useful features of cockpit is its ability to manage multiple servers at once. To do this all that is required is having multiple servers with cockpit installed and are able to communicate with each other. This can be done on the dashboard screen seen below. If the dashboard tab does not appear on your cockpit page you need to install the “cockpit-dashboard” package on your server.
![cockpit dashboard screen](https://user-images.githubusercontent.com/54682406/184718588-cca3a04c-841e-425d-abed-232c4b3d13aa.png)

Simply click on the blue plus icon to start the process of adding another server. You will be prompted to enter either the IP address or host name of the server you wish to manage. You can also change the color that will be given to the server which will show on the graph of the dashboard page.
![add machine prompt](https://user-images.githubusercontent.com/54682406/184718629-db837887-b1ac-484f-bedc-59a75f402af9.png)

When connecting to another server you may be prompted to enter credentials for the other server. You can either enter the credentials now to login or cockpit also gives you the option of synchronizing the accounts and passwords between your managed servers. For a more in-depth breakdown of user synchronization check out the [[Syncing users]] page.
![connectionlogin](https://user-images.githubusercontent.com/54682406/184718694-043dbd6b-05ed-492b-9c86-81764485abed.png)

