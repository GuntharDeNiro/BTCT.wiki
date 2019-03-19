## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)

# Getting started with Gunthy GUI

The new UI introduces a new way of handling strategies and pairs: you can now save presets of your settings for them to run at any time (called 'setups'). Get familiar with the basic concepts.


> **Only use the import function to import config.js files from the same Gunbot version!**




1. **Create a password for your Gunthy GUI.** When opening Gunthy GUI for the first time, you have to setup a password first. Make sure you remember it.

![screen shot 2018-04-23 at 10 56 21](https://user-images.githubusercontent.com/2372008/39117089-62947ba8-46e6-11e8-9d88-dae33a2420a2.png)

   ​

2. **Add your exchange API key & secret.** You only need to do this once. This is essential for Gunbot to be able to trade. 

   The first key you enter for an exchange is your master key, you don't need to add a second key if you want to trade using the master key. See [[Configuring Gunbot|Configuring Gunbot#Pairs]] for more information about key management.
  ​

![screen shot 2018-04-23 at 10 57 44](https://user-images.githubusercontent.com/2372008/39117125-7b8bec22-46e6-11e8-8a60-802f40f44c6a.png)

   

3. **Configure your trading strategies**. Edit all your strategy settings on a single page.


![screen shot 2018-04-23 at 11 00 10](https://user-images.githubusercontent.com/2372008/39117138-8d925b4a-46e6-11e8-9525-41bdc0f9bf5c.png)

   ​

4. **Create a setup and save it.** This is where you select your trading pairs and set strategies.


![screen shot 2018-04-23 at 11 02 02](https://user-images.githubusercontent.com/2372008/39117166-a00f564c-46e6-11e8-9f32-2c69f43b9977.png)



**Adding overrides** If you want to override settings for a single pair, do this on the edit setup page too.

![gui-override](https://user-images.githubusercontent.com/2372008/32993701-2b77d718-cd5c-11e7-9c5a-833a0b329974.gif)





5. **Preview your setup and run Gunbot at the dashboard** Use the preview function to double check on your setup before activating it,  When all looks good, run Gunbot directly from the dashboard.


  *You can have many different setups and run them all at the same time. You could for example have two setups for different exchanges.* 
  
  
  *If you've made any changes to a strategy or setup, you can apply these to a running setup on the dashboard.*


![screen shot 2018-04-23 at 11 03 11](https://user-images.githubusercontent.com/2372008/39117176-a9018a2c-46e6-11e8-8128-102c9de6c909.png)




> If you forget the password for Gunthy GUI, remove the file `db.sqlite` to create a new one. You will lose your settings by doing so.

