# Configuring Gunbot 

> **Important**: you don't need to edit config.js manually when you are using Gunthy GUI



All Gunbot settings are done in a single file names “config.js”. This is where you set up your exchange API keys, add pairs and define your strategies. When the config file is overwritten while Gunbot is running, the changed settings will be loaded automatically. Below you'll find detailed explanations of all the options in the configuration file.

Make sure that no parameters are removed when setting it up. Make sure the JSON-Formatting stays intact. Test for syntax errors on https://jsonlint.com, *always remove your API keys before testing!*



> **Contents:**
>
> 1. [Client](#client-settings)
> 2. [WebSockets](#webSockets-settings-ws)
> 2. [Bot](#bot-settings)
> 2. [TradingView](#tradingview-settings-part-of-bot-section)
> 2. [IMAP listener](imap-listener-settings-for-Tradingview-plugin)
> 2. [Exchanges](#exchanges)
> 2. [Pairs](#pairs)
> 2. [Strategy settings](#strategy-settings)



## Client settings

These settings are used to setup the port number and hostname to be used for the WebGUI. 

It is recommended to use the default values unless you know what you are doing.

| Parameter  | Default value | Description                              |
| ---------- | ------------- | ---------------------------------------- |
| `port`     | 3000          | You can change the port for the WebGUI here |
| `hostname` | 127.0.0.1     | The IP address or hostname to be used for the WebGUI. Defaults to your localhost. An external IP can also be set. |



## WebSockets settings (ws)

These settings are used to setup the port number and hostname for WebSockets. 

It is recommended to use the default values unless you know what you are doing.

| Parameter  | Default value | Description                              |
| ---------- | ------------- | ---------------------------------------- |
| `port`     | 5000          | You can change the port for WebSockets here. |
| `hostname` | 127.0.0.1     | The IP address or hostname to be used for WebSockets. Defaults to your localhost. An external IP can also be set. |



## Bot settings

These settings define the core behaviour of Gunbot.

It is recommended to use the default values unless you know what you are doing.



| Parameter                | Default value | Description                              |
| ------------------------ | ------------- | ---------------------------------------- |
| `debug`                  | false         | Used to show debug messages in the bot, when set to true. |
| `BOT_DELAY`              | 1             | *Values: numerical – represents a multiplier value used in the formula to delay the bot.* Bot will delay processing a new pair for a random amount of milliseconds. Useful for when Poloniex complains about sending to many requests. Formula: random value between 200 an 400 ms * BOT_DELAY |
| `interval_ticker_update` | 25000         | *Values: numerical – represents time in milliseconds.* This parameter defines after how many milliseconds new prices are being pulled from the exchange for each pair (default value of 25000 = 25 seconds). Set this to a lower value if you want Gunbot to retrieve prices faster, for example while you’re interested in following shorter trends.This value is related to "period_storage_ticker”, since it defines how often new prices are being added to the array. |
| `period_storage_ticker`  | 2000          | *Values: numerical - represent a number.* This parameter defines how many of the received prices from the exchange are being kept in the array for calculating other indicators. It is critical that you don’t set this value too low, otherwise you don’t have enough values for functions like the trend watcher or local EMA calculation. A new price gets added to this array every time the tickers are updated, or every time a new cycle starts faster than the set time for "interval_ticker_update" – the latter only happens if you run very little pairs in your bot. |
| `timeout_buy`            | 60000         | *Values: numerical – represent time in milliseconds.* This is an internal timeout that prevents the bot from buying again within the set amount of milliseconds after a buy order has been placed. |
| `timeout_sell`           | 60000         | *Values: numerical – represent time in milliseconds.* This is an internal timeout that prevents the bot from selling again within the set amount of milliseconds after a sell order has been placed. |
| `VERBOSE`                | true          | *Values: true or false*. Setting this to true will lead to more detailed information being shown in the console. |
| `WATCH_MODE`             | false         | *Values: true or false.* When set to true, Gunbot will process the configured pairs, but will not place actual buy or sell orders. Good for testing. |



### Tradingview settings (part of bot section)

These are only relevant if you’ve bought the Tradingview plugin, just leave it on the default values if you are not planning to use the plugin.



| Parameter               | Default Value | Description                              |
| ----------------------- | ------------- | ---------------------------------------- |
| `TV_GAIN`               | 0.6           | *Values: numerical – represent a percentage.* Set a minimum gain in % that trades initiated by Tradingview must comply to. When sell orders are being placed by Tradingview that would have a lower gain than this value, Gunbot will not place the order. Use this to prevent selling at loss. |
| `TV_TRADING_LIMIT`      | 0.001         | *Values: numerical – represent an amount in primary trading currency.* This value defines the trading limit for orders placed through Tradingview The default value of 0.001 would place maximum orders of 0.001 BTC when used on a BTC_x pair. |
| `TV_TRADING_LIMIT_BUY`  | 0.001         | *Values: numerical – represent an amount in primary trading currency.* This value defines the trading limit for orders placed through Tradingview The default value of 0.001 would place maximum orders of 0.001 BTC when used on a BTC_x pair. |
| `TV_PYRAMID`            | false         | *Values: true or false.* Setting this value to true enables the use of pyramid contracts through Tradingview.This might possibly trigger a large amount of trades. Be sure to have checked your strategy and balances before trying this. |
| `TV_TRADING_LIMIT_SELL` | 0.001         | *Values: numerical – represent an amount in primary trading currency.* This value defines the trading limit for limit sell orders placed through Tradingview The default value of 0.001 would place maximum orders of 0.001 BTC when used on a BTC_x pair. |
| `TV_PROTECTION`         | true          | *Values: true or false.* When set to true Gunbot will check there is an overall profit before selling, as specified in TV_GAIN. When set to false, Gunbot will execute all TradingView without interfering with a custom strategy. |
| `RETRY_TV_ORDER`        | false         | *Values: true or false.* This parameter can be used to prevent consecutive orders being placed when orders are not successful. Set this to false to disable looping of orders. |




## Imap listener settings (for Tradingview plugin)

These are only relevant if you’ve bought the Tradingview plugin, just leave it on the default values if you are not planning to use the plugin.



| Parameter            | Default Value                 | Description                              |
| -------------------- | ----------------------------- | ---------------------------------------- |
| `enabled`            | false                         | Set this to true to enable the Tradingview plugin. You need to acquire a licence for this. |
| `authorized_froms`   | [\"noreply@tradingview.com\"] | Set the Tradingview sender email address that you want to use. |
| `user`               | YOUR_EMAIL_HERE               | Set your own email address here. This address listens for mails from Tradingview. |
| `password`           | YOUR_PASSWORD_HERE            | Input the password for your own email address. |
| `host`               | imap.gmail.com                | The address of the IMAP server that the plugin needs to connect to. |
| `port`               | 993                           | The port number for the IMAP server      |
| `tls`                | true                          | Defines if TLS encryption is used for the IMAP connection. |
| `rejectUnauthorized` | false                         |                                          |



## Exchanges

In this section you insert your API key and secret for the exchanges you want to trade on. 
You don’t need to remove the exchanges you do not want to trade on.

The following options exist for each Exchange. Only fill in those that you actually need, and registered a Gunbot licence on. Gunbot requires all API permissions, except for withdrawals.



| Parameter | Default value        | Description                              |
| --------- | -------------------- | ---------------------------------------- |
| key       | YOUR_API_KEY_HERE    | Change this value to your Exchange API key |
| secret    | YOUR_SECRET_KEY_HERE | Change this value to the secret belonging to your API key |



## Pairs

In the pairs sections you can configure which pairs to use, on which exchange and which strategy should be used, optional overrides are possible. You need to remove any example pairs in the file that you are not planning to use.

The notation scheme for pairs is slightly different for each exchange, see the examples in the configuration fire. Configuring a pair trading BTC (primary) for LTC would look like this for each exchange:

- Poloniex: BTC_LTC
- Bittrex: BTC-LTC
- Kraken: XLTCXXBT
- Cryptopia: LTC_BTC

Configuring a pair to use bb as strategy, and override the DOUBLE_UP value set in the bb strategy would look like this:

`"BTC_DASH": { "strategy": "bb", "override": {"DOUBLE_UP": true}}`



## Strategy settings

Strategies use a generic set of parameters, which are mostly the same for each strategy. Only the relevant parameters are being used to process the strategy. 

Below you'll find details on every parameter. At the pages for strategy descriptions you can find details on how to use these exactly, and which parameters are relevant for each strategy.



| Parameter            | Default value | Description                              |
| -------------------- | ------------- | ---------------------------------------- |
| `TRADING_LIMIT`      | 0.001         | *Values: numerical – represent an amount in primary trading currency.* This value defines the trading limit for limit buy orders placed by Gunbot. The default value of 0.001 would place maximum orders of 0.001 BTC when used on a BTC_x pair. |
| `PERIOD`             | 15            | *Values: 1 / 5 / 15 / 30 / 60* – represents candlestick size in minutes |
| `BUY_LEVEL`          | 0.1           | *Values: numerical – represent a percentage.* Relevant: when gain is used as buying strategy – also acts as global protection against buying above EMA for other strategies. This setting can be used as protection against buying above EMA. The default value of 0.1% will prevent the bot from buying when the price is not at least >0.1 % under the lowest EMA. |
| `GAIN`               | 0.6           | *Values: numerical – represents a percentage.* Relevant: only when gain is used as selling strategy. This sets the target for selling with Gain as selling strategy. The bot will sell when the set percentage above last buying price is reached. |
| `EMA1`               | 16            | *Values: numerical – represents an amount of candlesticks.* Set this to the amount of candlesticks you want to use for your long EMA calculation. The closing price for each candle is used in the EMA calculation. For example: when you set PERIOD to 5, and want to have 2h for long EMA – you need to set EMA1 to 24 (24 * 5 mins). |
| `EMA2`               | 8             | *Values: numerical – represents an amount of candlesticks.* Set this to the amount of candlesticks you want to use for your short EMA calculation. The closing price for each candle is used in the EMA calculation. For example: when you set PERIOD to 5, and want to have 1h for short EMA – you need to set EMA2 to 12 (12 * 5 mins). |
| `HIGH_BB`            | 45            | *Values: numerical – represents a percentage.* Relevant: when bb is used as selling strategy & when DOUBLE_UP is activated. This sets the target for selling with bb as selling strategy. The bot will sell when the price hits a point 40% from HIGH_BB. |
| `LOW_BB`             | 45            | *Values: numerical – represents a percentage.* Relevant: only when bb is used as buying strategy. This sets the target for buying with bb as buying strategy. The bot will buy when the price hits a point 40% from LOW_BB. |
| `STDV`               | 2             | *Values: numerical (recommended: between 1.9 and 2.1)* – represents a multiplier value used in the bollinger bands calculation. Relevant: when using bb as buying or selling strategy & when DOUBLE_UP is activated. This value defines the multiplier used for calculation of the lower and upper bollinger bands. |
| `SMAPERIOD`          | 20            | *Values: numerical – represents a number of candlesticks.* This parameter defines the amount of periods to be used for the simple moving average calculation. Set this value to the value used to chart on the exchange. If you want to use SMA 20 on the exchange charts, set this value to 20. |
| `BUYLVL1`            | 0.6           | *Values: numerical – represents a percentage.* Relevant: only when stepgain is used as buying strategy. This sets the level 1 target for buying with stepgain as buying strategy. |
| `BUYLVL2`            | 2             | *Values: numerical – represents a percentage.* Relevant: only when stepgain is used as buying strategy. This sets the level 2 target for buying with stepgain as buying strategy. |
| `BUYLVL3`            | 70            | *Values: numerical – represents a percentage.* Relevant: only when stepgain is used as buying strategy. This sets the level 3 target for buying with stepgain as buying strategy. |
| `SELLLVL1`           | 0.6           | *Values: numerical – represents a percentage.* Relevant: only when stepgain is used as selling strategy. This sets the level 1 target for selling with stepgain as selling strategy. |
| `SELLLVL2`           | 2             | *Values: numerical – represents a percentage.* Relevant: only when stepgain is used as selling strategy. This sets the level 2 target for selling with stepgain as selling strategy. |
| `SELLLVL3`           | 70            | *Values: numerical – represents a percentage.* Relevant: only when stepgain is used as selling strategy. This sets the level 3 target for selling with stepgain as selling strategy. |
| `BUYLVL`             | 2             | *Values: 1 / 2 / 3 – represents steps.* Relevant: only when stepgain is used as buying strategy. This sets which step should be considered when using stepgain as buying strategy. 1: Buy when price drops below BUYLVL1 and stops dropping or hits BUYLVL2. 2: Buy when price drops below BUYLVL2 and stops dropping or hits BUYLVL3. 3: Buy when price hits BUYLVL3. |
| `SELLLVL`            | 2             | *Values: 1 / 2 / 3 – represents steps.* Relevant: only when stepgain is used as selling strategy. This sets which step should be considered when using stepgain as selling strategy. 1: Buy when price rises above SELLLVL1 and stops rising or hits SELLLVL2. 2: Buy when price rises above SELLLVL2 and stops rising or hits SELLLVL3. 3: Buy when price hits SELLLVL3. |
| `LASTPOINTS`         | 5             | *Values: numerical – represents a number prices from the array.* Relevant: only when stepgain is used as buying or selling strategy. This sets how many of the latest collected prices should be used as averaged value for LASTPOINTS in the trend watcher calculation. |
| `AVGPOINTS`          | 250           | *Values: numerical – represents a number prices from the array.* Relevant: only when stepgain is used as buying or selling strategy. This sets how many of the latest collected prices should be used as averaged value for AVGPOINTS in the trend watcher calculation. Uptrend: LASTPOINTS / AVGPOINTS =  >1  -  Downtrend: LASTPOINTS / AVGPOINTS =  <1 |
| `AVGMINIMUM`         | 0.00000001    | *Values: numerical – represents a price.* Relevant: only when stepgain is used as buying or selling strategy. This defines the minimum price level to consider in AVGPOINTS. |
| `PP_BUY`             | 0.00000001    | *Values: numerical – represents a price*. Relevant: only pp Is used as buying strategy. Set the exact price you want Gunbot buying for when using pp as buying strategy. |
| `PP_SELL`            | 0.12345678    | *Values: numerical – represents a price.* Relevant: only pp Is used as selling strategy. Set the excact price you want Gunbot buying for when using pp as selling strategy. |
| `PANIC_SELL`         | false         | *Values: true or false.* When set to true, all coins will be sold at market value. This can incur losses! |
| `DOUBLE_UP`          | false         | *Values: true or false.* When set to true, DOUBLE_UP will try to get rid of bags by averaging down. Works on all strategies. No limit is set for buy orders placed when averaging down, make sure you have enough of your primary currency available. Gunbot will start averaging down a bag when the higher Bollinger band value drops below the last bought price. |
| `DOUBLE_UP_CAP`      | 1             | *Values: numerical - represents a ratio.* This defines the ratio to the initial trading amount used for doubling up. Setting it to 5 would mean it uses a 5:1 ratio for averaging down (buying for max. 5x the initial trade amount to average down). It is recommended to set this as high as you can afford, to increase your chance to actually average down and sell at profit. This is a slower, more controlled way of averaging down. |
| `STOP_LIMIT`         | 60            | *Values: numerical – represents a percentage.* Sets a stop limit to sell a coin at a calculated loss. Setting a stop limit at 60 would cause that all balance for a coin is being sold when the current price is >60% lower than bought price. After a stop limit sell order has been placed, no further buy orders will be placed until the price reaches a point again that is above the level of that of the sell order, thus preventing a negative spiral where a rebuy would occur soon after hitting stop limit, because the price keeps dropping. |
| `BUY_ENABLED`        | true          | *Values: true or false.* Set this to false to prevent Gunbot from placing buy orders. |
| `MIN_VOLUME_TO_BUY`  | 0.0001        | *Values: numerical – represents the total value of a coins holdings in primary currency.* Sets a threshold for buy orders. If you own less than the set amount, buy orders will still be placed. This prevents owning very small quantities (dust) blocking buy orders. |
| `MIN_VOLUME_TO_SELL` | 0.0001        | *Values: numerical – represents the total value of a coins holdings in primary currency.* Sets a threshold for sell orders. If you own less than the set amount, sell orders will not be placed and the bot goes into buying mode again. |
| `TSSL`               | true          | *Values: true or false.* Used to enable the use of trailing stop / stop loss. Setting this to true basically overrules your `STOP_LIMIT` settings, and could override your sell strategy. |
| `TSSL_RANGE`         | 0.6           | *Values: numerical – represents a range expressed as a percentage.* The range sets a lower and upper boundary respective to your bought price, whichever is reached first will trigger an action. When the lower boundary is hit, a sell order will be placed (similar to stop limit). When the upper boundary is hit, the range moves up to the new value. Example: you bought at 100, and set `TSSL_RANGE` at 0.5, the lower boundary will be 95, the higher 105. If 95 is hit, a sell order will be placed. When 105 would be reached, a new trailing range of 100 to 110 would be set, allowing you to trail prices trending upwards in relatively safe way. |
| `TSSL_PROFIT_ONLY`   | true          | *Values: true or false.*  Setting this to true will enable `TSSL` only after reaching the profit target of your strategy, enabling you to trail profits even further, with a limited risk. |
| `TSSL_TARGET_ONLY`   | true          | *Values: true or false.* Setting this to true protects you from sell orders at loss when using tssl as strategy. When set to false, hitting the lower boundary of the range set directly after buying leads to a sell at loss. |
| `RSI_BUY_LEVEL`      | 30            | *Values: numerical, ranging between 0 and 100.* Set the RSI to the level you want to buy at. Can only be used in bbrsi in combination with Bollinger Bands |
| `RSI_SELL_LEVEL`      | 70            | *Values: numerical, ranging between 0 and 100.* Set the RSI to the level you want to sell at. Can only be used in bbrsi in combination with Bollinger Bands |
| `BUY_RANGE`          | 0.6           | *Values: numerical – represent a percentage.* This sets the buy range for pure tssl. Setting a range of 0.5% at a current price of 0.1 would set a range between 0.095 and 0.105. Only used in slls strategy. |
| `SELL_RANGE`         | 0.6           | *Values: numerical – represent a percentage.* This sets the sell range for pure tssl. Setting a range of 0.5% at a bought price of 0.1 would set a range between 0.095 and 0.105. Only used in slls strategy. |
| `BOUGHT_PRICE`         | 0.6           | *Values: numerical – represent a price.* Only to be used as override for pairs, use this to manually enter the last (or average) bought price when Gunbot can no longer retrieve it from the exchange |
