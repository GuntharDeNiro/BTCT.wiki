## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)

# What's new in Gunbot v11

Here's a quick overview of the most important changes introduced with Gunbot v11.



***



### Upgrading

Download the update and unpack it to a new folder, copy the <code>config.js</code> and <code>gunbotgui.db</code> files from your previous v10 installation into the new folder to keep your settings. In case you used https for the v10 gui, also make sure to copy both the key and certificate files to the new folder.

If you have pairs that are already in DU or RT, also copy the /json folder from v10 to v11.

New strategy parameters for v11 will be automatically added through the gui the first time you update a strategy.

*Due to new libraries used, you cannot simply overwrite the executable for this release.*

***



## New features

- **Huobi support:** Gunbot now supports trading at Huobi.
- **Improved indicators and charts:** tuning of indicators to better match TradingView, indicators shown in the GUI now match the indicator data Gunbot works with.
- **Mobile optimization:** the GUI is now optimized for use on mobile devices.
- **TV margin trading:** margin trading using the TradingView add-on is now supported at Huobi and Bitfinex.
- **Multiple base:** the new <code>MULTIPLE_BASE</code> lets you trade the same coin with multiple base currencies.
- **Override trading limit for TV:** specify the trading limit in buy alerts to override your config: BUY_POLONIEX_BTC-ETH_0.01
- **Stop trading after a number of sell orders**: with <code>COUNT_SELL</code> you can disable trading after a configurable number of executed strategy sell orders.
- **Automatically disable bought price override:** you can now leave a <code>BOUGHT_PRICE</code> in place after you've set it, it is automatically disabled as soon as a valid price is available at the exchange.
- **Configurable buyback level for RT:** with <code>RT_BUY_UP_LEVEL</code> you can specify when to buy back quote units, in previous versions this was hardcoded to the break-even point.
- **Ichimoku:** implement <code>DISPLACEMENT</code>.
- **Improved portfolio value calculation:** portfolio value calculation no longer depends on a third party conversion service.
- **Stop limit / panic sell orders as market:** where supported, stop limit orders are now placed as market orders to increase the likelyhood of filling them asap.
- **Gain protection for all strategies:** every sell method can now optionally use gain protection.
- **Stepgain XTrend:** the use of XTrend to confirm orders with stepgain is now optional, trading without this confirmation roughly equals the legacy stepgain behavior.
- **Numerical DCA method:** Double Up can now be used without any indicators, working purely with price changes.
- **Never buy above:** only allow buy orders at a configurable percentage below the last sell rate.
- **New strategy presets:** every new installation now includes several new strategy presets.





## Bugfixes

Most critical issues were already patched in the bugfix releases for v10. Notable new fixes:

- Improved load times for the GUI on the dasbhoard and charts pages. Mitigating timeout errors during GUI load.
- Allow Bittrex International users to use Gunbot on the new platform.
- Several fixes for <code>KEEP_QUOTE</code>.
- Depreciating the separate RT process for stepgain. The normal RT process is now used.
- Fix several issues where partially filled orders would mess with RT.

------



#### Archive

[[Changes in v10|New in 10]]

[[Changes in v9.4.3|New in 943]]

[[Changes in v8.0.3|New in 803]]

[[Changes in v7.0.2|New in 702]]

[[Changes in v7.0.1|New in 701]]

[[Changes in v6.0.2|New in 602]]

[[Changes in v6.0.1|New in 601]]