## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Advanced Gunbot usage

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

> **Contents:**
> 1. [Run the GUI on https with a self-signed certificate](#run-the-gui-on-https-with-a-self-signed-certificate)
> 2. [Run multiple Gunbot instances (including GUI)](#run-multiple-gunbot-instances-including-gui)
> 3. [Load external config.js](#load-external-configjs)


## Run the GUI on https with a self-signed certificate

To run the GUI on https, you'll need a certificate. Below are instructions to generate a self-signed certificate on Windows, Mac and Linux. 

> **Note:** certificates from common SSL providers work too. Just make sure to rename the files and change the file extensions to .crt and .key, then place the files in the Gunbot folder.

Make sure to set the <code>https</code> parameter in <code>config.js</code> to <code>true</code> to actually enable https after creating a certificate. 

When connecting to the GUI for the first time, you'll probably encounter a browser warning due to the use of a self-signed certificate. Create a permanent exception to not get warned again on the same browser.


#### Windows

1. [Download](https://slproweb.com/products/Win32OpenSSL.html) and install OpenSSL for windows
2. Go to the following folder: C:\OpenSSL-Win64\bin\
3. Right click "openssl" and run as administrator, a cmd window opens
4. Run the following command: <code>req -newkey rsa:2048 -nodes -keyout localhost.key -x509 -days 365 -out localhost.crt</code> (you'll be asked to fill in some details, you can do this or leave the fields blank by hitting enter several times)
5. Copy the <code>localhost.key</code> and <code>localhost.crt</code> from C:\OpenSSL-Win64\bin\ to your Gunbot folder


#### Mac

1. Open a terminal window and navigate to your Gunbot folder
2. Run the following command <code>openssl req -newkey rsa:2048 -nodes -keyout localhost.key -x509 -days 365 -out localhost.crt</code> and make sure to enter the country code field. The rest can be left blank


#### Linux

1. Open a terminal window and navigate to your Gunbot folder. Possibly you'll need to install openssl through your package manager first.
2. Run the following command <code>openssl req -newkey rsa:2048 -nodes -keyout localhost.key -x509 -days 365 -out localhost.crt</code> and make sure to enter the country code field. The rest can be left blank.





## Run multiple Gunbot instances (including GUI)

To run multiple instances of Gunbot, just make a copy of its folder for each instance and make sure the following settings parameters are unique for each instance:

- <code>port</code> - both in the GUI and ws section
- <code>clientport</code> - in the ws section
- <code>TOKEN</code> in the bot section



## Load external config.js 

You can load config.js from a URL by starting Gunbot manually from a terminal and set the external location in an extra parameter. 

Example:

> ./gunthy-linx64 config=https://gunthy.org/config.js

