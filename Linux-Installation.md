# Install Gunbot on Linux

> Go to download page and get Gunbot XT Edition: https://github.com/GuntharDeNiro/BTCT/releases
>
> Requisites like node.js and pm2 are bundled with Gunbot, you don't need to install these.



1. Unpack the release .zip file in a new folder. Then, from a terminal window, make sure both Gunbot and Gunthy GUI are executable:

   `chmod +x gunthy-linx64`

   `chmod +x gunthy-gui-linx64`

2. Start running Gunthy GUI with the following command. Keep this terminal window open.

   `./gunthy-gui-linx64`

3. Open `localhost:5000`  in a browser on the same system. (modern browsers recommended, preferably Chrome or Firefox)




> Depending on your systems settings, you may need to add a firewall rule to allow for incoming and outgoing traffic on TCP port 5000.



If you don't want to use Gunthy GUI, you can start running Gunbot core with:

`./gunthy-linx64`


> Having problems? Go to [[Troubleshooting|Troubleshooting]]