# Gunbot Quickstart Guide

> **Contents:**
>
> 1. [Download Gunbot](#1-download-gunbot)
> 2. [Installation](#2-unpack--install)
> 3. [Running the GUI](#3-run-gunthy-gui)
> 4. [Optional: manually edit config.js](#optional-manually-setup-the-json-configuration-file)
> 5. [Learn about Gunbot strategies](#learn-about-gunbot-strategies)




## 1. Download Gunbot

Download your copy of Gunbot: https://github.com/GuntharDeNiro/BTCT/releases

In case you have a license for Gunbot Lite edition: use the software package as provided by your reseller - there is no public download link for Lite.



## 2. Unpack & install 

Gunbot has an easy installation process: you only need to unpack the zip file in a new folder. 

Instructions per operating system:

- [[Windows installation|Windows installation]]
- [[Mac OSX installation|Max OSX installation]]
- [[Linux installation|Linux installation]]
- [[ARM installation|ARM Installation]]




## 3. Run Gunthy GUI 

> Starting with Gunbot XT Edition a new browser based UI is officially available! Features at launch:
>
> - Easily configure all essential bot settings 
> - New setup system: save multiple presets for selected pairs and trading settings
> - Dashboard to select your setup and start running Gunbot



To start Gunthy GUI , run the gunthy-gui executable and open the following address in a browser on the same system: `localhost:5000` (modern browsers recommended, preferably Chrome or Firefox).


[[Getting started with Gunthy UI|Using Gunthy GUI]]

[[Read about how trading pairs work in Gunbot|Configuring-Gunbot#pairs]]



## Optional: manually setup the JSON configuration file

If you prefer running Gunbot without GUI, you need to edit the `config.js`  file with a text editor to get started. This is the only configuration file for Gunbot, it is where you add your exchange keys, edit your bot settings & strategies and add trading pairs. 


[[Detailed information about all configuration options|Configuring Gunbot]]




## Learn about Gunbot strategies

Read up on the different strategies you can use to automatically trade with Gunbot. 

You can use the provided presets for strategies, or decide to customize every aspect of the strategies.

You can change the strategy for a trading pair anytime. In case the bot previously bought an asset, it will sell it using the new strategy.

[[Detailed information about Gunbot strategies|About Gunbot strategies]]







