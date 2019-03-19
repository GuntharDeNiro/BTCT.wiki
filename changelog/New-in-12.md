## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)

# What's new in Gunbot v12

Here's a quick overview of the most important changes introduced with Gunbot v12.



***



### Upgrading

Download the update and unpack it to a new folder, copy the <code>config.js</code> and <code>gunbotgui.db</code> files from your previous v11 installation into the new folder to keep your settings. In case you used https for the gui, also make sure to copy both the key and certificate files to the new folder.

If you have pairs that are already in DU or RT, also copy the /json folder from v11 to v12.

New strategy parameters for v12 will be automatically added through the gui the first time you update a strategy.

*Due to new libraries used, you cannot simply overwrite the executable for this release.*


**Download your copy of Gunbot:**

Gunbot Standard edition and higher: https://github.com/GuntharDeNiro/BTCT/releases

Gunbot Starter edition: https://github.com/GuntharDeNiro/Gunthy/releases/



***



## New features / changes

- **Bitmex support:** Gunbot now supports leveraged trading at Bitmex and Bitmex testnet. The new <code>PRE_ORDER</code> function lets you get ahead of the order book to increase the chance limit orders get filled. With <code>MAKER_FEES</code> all trades can be placed as post only orders, making Gunbot a market maker!
- **Margin trading strategies:** Strategies for Bitmex offer triggers to go long, short, stop and close on the desired ROE - or trail ROE up!
- **Blockchain license verification**: Using GUNTHY token, it is now possible to self-manage your API keys for free. Read more about [[Managing API keys|API key management]].
- **Improved ichimoku:** Both the [[regular|Ichimoku]] and [[margin|Ichimoku margin]] version of the ichimoku strategy got a lot more powerful, you can now choose to open and close trades using either Tenkan-Sen, Kumo or Kijun-Sen.
- **Market orders:** Option to use market orders instead of limit orders, customizable for all order types. Works on exchanges that support Market orders: Binance, Bitfinex, Bitmex, Coinbase Pro, Kraken and Poloniex.
- **List view in GUI dashboard**: New list view for pairs on the dashoard: all relevant info in one quick overview, improves load times especially for setups with many trading pairs.
- **Chart improvements**: The GUI can now show all Gunbot supported indicators. Trading targets are now shown in charts.
- **Renko candles:** You can now use Renko candles instead of regular candle sticks (Currently only works for margin trading with ichimoku).
- **Deprecating <code>CANCEL_ORDERS_CYCLE_CAP</code> except when using <code>MAKER_FEES</code>**: orders are now only automatically cancelled if bid/ask are above/below the order rate. 
- **Retain GUI access on startup errors**: Automatically stop Gunbot core when ran without pairs. If startup errors occur, a Telegram notification is sent and core gets stopped. 
- **Dark theme for the settings page**: the settings page in the GUI is now dark.
- **Renamed executables**: the main executable files got renamed to be more coherent between operating systems.
- **Various small changes**



## Bugfixes

Many critical issues were already patched in the bugfix releases for v11. Notable new fixes:

- Fix an issue that would not save some settings changes made in the GUI.
- Work around Binance "minPrice" / "maxPrice" being 0.
- Improved handling of PAX & TUSD as base currency.
- Improved handling of sell orders at Binance.
- Fixes to SMACROSS, MACD and MACDH that prevented trades in specific conditions.
- Fix "RSI undefined" callback.
- Make sure a pair actually sold before letting <code>COUNT_SELL</code> disable it.
- Fix support for TUSD as base currency at Binance.
- Fix libraries for Raspberry Pi support.
- Reduced data/resource usage for the GUI.
- [Workaround](TradingView#to-close-positions-at-bitfinex-use-the-following-alerts) for an issue with Bitfinex not accepting close orders. 
- Fix an issue that reset DU count after a partial sell order.
- Fix an issue with marging trading through TV add-on on Huobi.
- Various smaller fixes.


------



#### Archive

[[Changes in v11|New in 11]]

[[Changes in v10|New in 10]]

[[Changes in v9.4.3|New in 943]]

[[Changes in v8.0.3|New in 803]]

[[Changes in v7.0.2|New in 702]]

[[Changes in v7.0.1|New in 701]]

[[Changes in v6.0.2|New in 602]]

[[Changes in v6.0.1|New in 601]]