# Getting started with Gunthy GUI

The new UI introduces a new way of handling strategies and pairs: you can now save presets of your settings for them to run at any time (called 'setups'). Get familiar with the basic concepts.


> **Only use the import function to import config.js files from the same Gunbot version!**




1. **Create a password for your Gunthy GUI.** When opening Gunthy GUI for the first time, you have to setup a password first. Make sure you remember it.

   ​

2. **Add your exchange API key & secret.** You only need to do this once. This is essential for Gunbot to be able to trade. 

   The first key you enter for an exchange is your master key, you don't need to add a second key if you want to trade using the master key. See [[Configuring Gunbot|Configuring Gunbot#Pairs]] for more information about key management.

   ​


![masterkey](https://user-images.githubusercontent.com/2372008/34016571-b5eb853c-e122-11e7-87e5-bb13e0becb4f.png) 

   

3. **Configure your trading strategies**. Edit all your strategy settings on a single page.


![ui-api-keys](https://user-images.githubusercontent.com/2372008/32149960-60d66b96-bd0c-11e7-975d-8e8e45d65cb0.png) 

   ​

4. **Create a setup and save it.** This is where you select your trading pairs and set strategies.


![setup701](https://user-images.githubusercontent.com/2372008/34016572-b60de050-e122-11e7-9cab-8e274d871f35.png) 



**Adding overrides** If you want to override settings for a single pair, do this on the edit setup page too.

![gui-override](https://user-images.githubusercontent.com/2372008/32993701-2b77d718-cd5c-11e7-9c5a-833a0b329974.gif)






5. **Preview your setup and run Gunbot at the dashboard** Use the preview function to double check on your setup before activating it,  When all looks good, run Gunbot directly from the dashboard.

  *You can save many different setups. If you want to run another setup, you can stop running the current one on the dashboard before starting another setup. You could for example have two setups containing the same pairs but different strategy settings for bearish or bullish markets.* *If you've made any changes to a strategy or setup, you can apply these to a running setup on the dashboard.*


 ![ui-dashboard](https://user-images.githubusercontent.com/2372008/32149963-61875064-bd0c-11e7-927e-8fe5a3b723a9.png)




> If you forget the password for Gunthy GUI, remove the file `db.sqlite` to create a new one. You will lose your settings by doing so.

