# Gunbot settings 

> **Important**: you don't need to edit config.js manually when you are using the Gunbot GUI. All settings described on this page can be changed from the GUI.


All Gunbot settings are done in a single file named “config.js”. This is where you set up your exchange API keys, add pairs and define your strategies. When the config file is overwritten while Gunbot is running, the changed settings will be loaded automatically. Below you'll find detailed explanations of all the options in the configuration file.


Make sure that no parameters are removed when setting it up. Make sure the JSON-formatting stays intact. Test for syntax and parameter errors on https://gunbot.tools



> **Contents:**
> 1. [Bot](#bot-settings)
> 2. [Telegram](#telegram-settings-part-of-bot-section)
> 3. [TradingView](#tradingview-settings-part-of-bot-section)
> 4. [GUI](#gui-settings)
> 5. [IMAP listener](#imap-listener-settings-for-tradingview-plugin)
> 6. [WebSockets](#websockets-settings-ws)
> 7. [Exchanges](#exchanges)
> 8. [Pairs](#pairs)
> 9. [Strategies](#strategy-settings)





## Bot settings

These settings define the core behavior of Gunbot.



<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Default value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><h5><code>MULTIPLE_BASE</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false</strong></em>. 

<br>Use this option to trade pairs with cross-over between quote and base (for example BTC-ETH and ETH-ADA). When enabled, Gunbot won't sell all available quote units when selling, instead it will only sell the invested funds. Also affect the TradingView add-on.</td>
</tr>
<tr>
<td><h5><code>debug</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false</strong></em>. 

<br>Used to show debug messages in the bot, when set to true. Only use this if you really need to debug something.</td>
</tr>
<tr>
<td><h5><code>BOT_DELAY</code></h5></td>
<td>1</td>
<td><strong><em>Values: numerical – represents time in seconds.</strong></em> 

<br>Bot will delay processing a new pair for a set amount of seconds.

Useful for when Gunbot requests data faster than the exchange API is allowing you to do. As the needed delay depends on the amount of pairs and the speed your system needs to cycle pairs, there are no recommended values. 

This is the global setting for bot delay, when it's set higher than the exchange specific delay in the exchange section, <code>BOT_DELAY</code> applies.</td>
</tr>
<tr>
<td><h5><code>BOT_CCLEAN</code></h5></td>
<td>2</td>
<td><strong><em>Values: numerical – represents time in hours.</strong></em> 

<br>This parameter forces the Gunbot cache to be cleaned by restarting the bot every x hours. This setting does not trigger <code>TRADES_TIMEOUT</code>. 

Only set this to a low value when your bot actually has problems not trading after a longer period of use.</td>
</tr>
<tr>
<td><h5><code>CANCEL_ORDERS_ENABLED</code></h5></td>
<td>true</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>When set to true, the bot will remove unfulfilled orders when the price has moved away from the buy or sell price for unfulfilled orders. Set this to false if you trade manually on pairs you also run with Gunbot.</td>
</tr>
<tr>
<td><h5><code>CANCEL_ORDERS_CYCLE_CAP</code></h5></td>
<td>10</td>
<td><strong><em>Values: numerical – represents a number of cycles.</strong></em> 

<br>Defines the number of cycles to wait before the bot is allowed to cancel open orders.</td>
</tr>
<tr>
<td><h5><code>RESERVE_PILE_UP</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>When set to true, trading gains will be automatically added to the funds reserve.</td>
</tr>
<tr>
<td><h5><code>interval_ticker_update</code></h5></td>
<td>25000</td>
<td><strong><em>Values: numerical – represents time in milliseconds.</strong></em> 

<br>This parameter defines after how many milliseconds new prices are being pulled from the exchange for each pair (default value of 25000 = 25 seconds). 

The default value should almost always be good enough, only change this if you know what you are doing.

Set this to a lower value if you want Gunbot to retrieve prices faster, for example while you’re interested in following shorter trends.This value is related to <code>period_storage_ticker</code>, since it defines how often new prices are being added to the array.</td>
</tr>
<tr>
<td><h5><code>period_storage_ticker</code></h5></td>
<td>2000</td>
<td><strong><em>Values: numerical - represent a number.</strong></em> 

<br>This parameter defines how many of the received prices from the exchange are being kept in the array for calculating other indicators. It is critical that you don’t set this value too low, otherwise you don’t have enough values for functions like the trend watcher or local EMA calculation. 

A new price gets added to this array every time the tickers are updated, or every time a new cycle starts faster than the set time for <code>interval_ticker_update</code> – the latter only happens if you run very little pairs in your bot.</td>
</tr>
<tr>
<td><h5><code>timeout_buy</code></h5></td>
<td>60000</td>
<td><strong><em>Values: numerical – represent time in milliseconds.</strong></em> 

<br>This is an internal timeout that prevents the bot from buying again within the set amount of milliseconds after a buy order has been placed.</td>
</tr>
<tr>
<td><h5><code>timeout_sell</code></h5></td>
<td>60000</td>
<td><strong><em>Values: numerical – represent time in milliseconds.</strong></em> 

<br>This is an internal timeout that prevents the bot from selling again within the set amount of milliseconds after a sell order has been placed.</td>
</tr>
<tr>
<td><h5><code>VERBOSE</code></h5></td>
<td>true</td>
<td><strong><em>Values: true or false</strong></em>. 

<br>Setting this to true will lead to more detailed information being shown in the console.</td>
</tr>
<tr>
<td><h5><code>WATCH_MODE</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>When set to true, Gunbot will process the configured pairs, but will not place actual buy or sell orders. Good for testing.</td>
</tr>
<tr>
<td><h5><code>json_output</code></h5></td>
<td>./json</td>
<td><strong><em>Values: string - represents a path.</strong></em> 

<br>The path to save JSON state files for pairs.</td>
</tr>
<tr>
<td><h5><code>withdraw_address</code></h5></td>
<td></td>
<td>Set a valid BTC wallet address to enable automatic withdraws each time the threshold is reached.</td>
</tr>
<tr>
<td><h5><code>withdraw_threshold</code></h5></td>
<td>0.5</td>
<td><strong><em>Values: numerical - represents an amount of BTC.</strong></em> 

<br>Set the amount of BTC to be accumulated with <code>RESERVE_PILE_UP</code> before an automatic withdraw will be executed.</td>
</tr>
<tr>
<td><h5><code>BEST_CURRENCIES</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>Enable suggestions for good pairs to trade on. This feature is under development and does currently not work.

Suggestions show in your Gunbot logs and can be configured by <code>MINIMUM_VOLUME_GOOD_CURRENCY</code> and <code>MINIMUM_VARIATION_SUGGEST_TRADE</code>.</td>
</tr>
<tr>
<td><h5><code>MINIMUM_VOLUME_GOOD_CURRENCY</code></h5></td>
<td>200</td>
<td><strong><em>Values: numerical - represents 24h volume in base currency.</strong></em> 

<br>Sets the trading volume threshold for pair suggestions.</td>
</tr>
<tr>
<td><h5><code>MINIMUM_VARIATION_SUGGEST_TRADE</code></h5></td>
<td>1</td>
<td><strong><em>Values: numerical - represents an amount of BTC.</strong></em> 

<br>Sets the minimum 24h variance for pair suggestions. Volatility is calculated by the distance from current price to the lowest and highest prices.</td>
</tr>
</tbody>
</table>


### Telegram settings (part of bot section)

When you want Gunbot to send Telegram notifications of every trade placed, this is where you set that up.
Steps needed:
1. Talk to [@botfather](https://telegram.me/botfather). Create a new bot with the command /newbot and choose a name and username for your bot. Save the bot token shown
2. Talk to [@myidbot](https://telegram.me/myidbot) to see your Chat ID, save it.
3. Enable Telegram notifications for Gunbot, and enter the token and ID you've just gathered.
4. Start a chat with the username you've picked for your bot, and hit the start button. 


<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><h5><code>TELEGRAM_ENABLED</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>Enable this to have Gunbot send notifications through Telegram of every trade it makes.</td>
</tr>
<tr>
<td><h5><code>TELEGRAM_NICK</code></h5></td>
<td>Gunbot</td>
<td><strong><em>Values: string. </strong></em>  

<br>Each trade notification starts with the nickname set here. Use this to easily check from which bot instance the notifications have been sent.</td>
</tr>
<tr>
<td><h5><code>TOKEN</code></h5></td>
<td>YOURTOKEN</td>
<td><strong><em>Values: string. </strong></em> 

<br>The Telegram token for your bot.</td>
</tr>
<tr>
<td><h5><code>chat_id</code></h5></td>
<td>&quot;123456789&quot;</td>
<td><strong><em>Values: string.</strong></em>  

<br>The Chat ID for your bot to send its messages to.

<strong>Valid options:</strong><br>


<strong>&quot;12345&quot;</strong><br>
A positive integer, to send messages directly to a telegram user. Use this method when you just want to receive notifications for your personal use.

To find your telegram id, send /start to [@MyTelegramID_bot](https://t.me/MyTelegramID_bot) and it will respond with your ID.<br><br>

<strong>&quot;-12345&quot;</strong><br>
A negative integer, to send messages to a group chat. 

The easiest way to obtain a groups id, is to open https://web.telegram.org login, and navigate to the group.
Now pay attention to the URL, you should see something like https://web.telegram.org/#/im?p=g12345 - the number after the p=g part is the group id.<br>

This must be listed in chat_id with a - symbol in front, in this case &quot;-12345&quot;
</td>
</tr>
<tr>
<td><h5><code>TG_PL_ONLY</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em>  

<br>Optional parameter. When enabled notifications will be only sent for strategy sell orders.</td>
</tr>
<tr>
<td><h5><code>TG_ORDER_TIMEOUT</code></h5></td>
<td>0</td>
<td><strong><em>Values: numerical, represent time in seconds.</strong></em>  

<br>When set above 0, you'll receive a Telegram dialog to manually allow or deny every order Gunbot wants to place. During the set amount of seconds you can choose to allow the order (and it will immediately be placed) or deny it. After the timeout passes without reply, the order will be placed at the exchange.</td>
</tr>
<tr>
<td><h5><code>TG_TEST</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em>  

<br>Enable this to test if your Telegram bot is working. A test message will be sent on the first round for each pair. Disable after verifying your bot works.</td>
</tr>
</tbody>
</table>



### Tradingview settings (part of bot section)

Detailed settings descriptions for the [[Tradingview add-on|TradingView]] are available on a dedicated page.



## GUI settings

Settings related to the Gunbot GUI.


<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><h5><code>enabled</code></h5></td>
<td>true</td>
<td>Set this to false to disable the GUI.</td>
</tr>
<tr>
<td><h5><code>start</code></h5></td>
<td>false</td>
<td>When set to false, Gunbot starts the GUI but does not process pairs until the core is started from the GUI. In case you don't want to use the GUI, set this to true.</td>
</tr>
<td><h5><code>port</code></h5></td>
<td>5000</td>
<td>The port number for the GUI.</td>
</tr>
<tr>
</tr>
<td><h5><code>https</code></h5></td>
<td>false</td>
<td>Set this to true to run the GUI via https only. This requires that you generate a key pair and save these in your Gunbot folder.</td>
</tr>
<tr>
<td><h5><code>key</code></h5></td>
<td>localhost.key</td>
<td>Defines the filename of your private key used for running the GUI via https.</td>
</tr>
<tr>
<td><h5><code>cert</code></h5></td>
<td>localhost.cert</td>
<td>Defines the filename of your certificate used for running the GUI via https.</td>
</tr>
<tr>
<td><h5><code>networktraffic</code></h5></td>
<td>false</td>
<td>Set this to true to show GUI network traffic requests in Gunbot logs. Can be usefull for debug purposes.</td>
</tr>
<tr>
<td><h5><code>login</code></h5></td>
<td>true</td>
<td>Set this to true to enable password authentication. The password is setup using the GUI. In case you need to reset your password, set this to false.</td>
</tr>
<tr>
<td><h5><code>twoFA</code></h5></td>
<td>false</td>
<td>Set this to true to enable two factor authentication. This is setup using the GUI. In case you need to reset 2FA, set this to false.</td>
</tr>
<tr>
<td><h5><code>trade</code></h5></td>
<td>true</td>
<td>Set this to true to receive trade notications in the GUI.</td>
</tr>
<tr>
<td><h5><code>callback</code></h5></td>
<td>false</td>
<td>Set this to true to receive callback notications in the GUI.</td>
</tr>
<tr>
<td><h5><code>error</code></h5></td>
<td>true</td>
<td>Set this to true to receive error notications in the GUI.</td>
</tr>
</tbody>
</table>


## IMAP listener settings (for Tradingview plugin)

Detailed settings descriptions for the [[Tradingview add-on|TradingView]] IMAP listener available on a dedicated page.



## WebSockets settings (ws)

These settings are used to setup the port number and hostname for WebSockets. 

It is recommended to use the default values unless you know what you are doing.

<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Default value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><h5><code>port</code></h5></td>
<td>5001</td>
<td>You can change the port for WebSockets here.</td>
</tr>
<tr>
<td><h5><code>clientport</code></h5></td>
<td>3000</td>
<td>You can change the client port for third party web interfaces here.</td>
</tr>
<tr>
<td><h5><code>hostname</code></h5></td>
<td>127.0.0.1</td>
<td>The IP address or hostname to be used for WebSockets. Defaults to your localhost. An external IP can also be set.</td>
</tr>
</tbody>
</table>






## Exchanges

In this section you insert your API key and secret for the exchanges you want to trade on. 
You don’t need to remove the exchanges you do not want to trade on.

> You can run pairs on multiple exchanges in one Gunbot instance. Exchanges cycle independent from each other.

If you want to use a different API key for trading than the one you initially registered with us, no problem! You can just use a new key without contacting support. Do make sure you keep the initially registered key active.

The following options exist for configuring exchange keys. Only fill in those that you actually need, and registered a Gunbot licence on. 

[[Required permissions|api]] for API keys are different for each exchange.



<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><h5><code>masterkey</td>
<td>YOURMASTERAPIKEY</td>
<td>The exchange key used for your Gunbot purchase (or the last registered key). 

<br>Used for authentication with the Gunbot license server. Not necessarily used for trading, key needs to exist at the exchange.</td>
</tr>
<tr>
<td><h5><code>mastersecret</code></h5></td>
<td>YOURMASTERSECRETKEY</td>
<td>The secret belonging to the key used for your Gunbot purchase (or the last key support swapped).</td>
</tr>
<tr>
<td><h5><code>key</code></h5></td>
<td>YOURAPIKEY</td>
<td>The exchange API key you want to use for trading with Gunbot. 

<br>Needs to be on the same exchange account as the masterkey and needs to have trading permissions. You can also enter the master key here again to trade with this key.</td>
</tr>
<tr>
<td><h5><code>secret</code></h5></td>
<td>YOURSECRETKEY</td>
<td>Change this value to the secret belonging to your API key that you want to use for trading.</td>
</tr>
<tr>
<td><h5><code>clientId</code></h5></td>
<td>YOURCLIENTID</td>
<td>Enter your CEX client ID. Only relevant for CEX.</td>
</tr>
<tr>
<td><h5><code>passphrase</code></h5></td>
<td>YOURPASSPHRASE</td>
<td>Enter your GDAX API passphrase. Only relevant for GDAX.

<br>In case you use a different trading key than your master key, make sure that both keys use the same passphrase.</td>
</tr>
<tr>
<td><h5><code>delay</code></h5></td>
<td>1</td>
<td><strong><em>Values: numerical – represents time in seconds.</strong></em> 

<br>Bot will delay processing a new pair for a set amount of seconds.

Useful for when Gunbot requests data faster than the exchange API is allowing you to do. As the needed delay depends on the amount of pairs and the speed your system needs to cycle pairs, there are no recommended values. 

This is exchange specific setting for delaying pair processing, it applies when it is set higher than the global <code>BOT_DELAY</code> parameter.</td>
</tr>
</tbody>
</table>


> ### YOU ARE RESPONSIBLE FOR YOUR OWN KEYS. DO NOT LOSE YOUR MASTER KEY AND MASTER SECRET. EVER.
>
> Make absolutely sure you safely keep a copy of your master key and secret. Never deactivate two factor authentication at your exchange when not strictly needed.





## Pairs

In the pairs sections you can configure which pairs to use, on which exchange and which strategy should be used, optional overrides are possible. You need to remove any example pairs in the config.js file that you are not planning to use. Pairs need to be written in CAPS.

The set base coin is the one you want to accumulate. You use the base coin to buy another asset, and sell it back for profit in the base currency. Gunbot will always sell all assets when selling, and will buy according to your set trading limit.

Gunbot normalizes pair notation, so all pairs for all exchanges follow the same logic:

**BASECOIN-QUOTECOIN**



All pairs with BTC as base currency are written like:

**BTC-ETH, BTC-OK, BTC-XLM**



All pairs with USDT as base currency are written like:

**USDT-BTC, USDT-ETH, USDT-XMR**



For a few coins on Bitfinex, the API display name is required. These are:

IOTA = **IOT**

DASH = **DSH**

QTUM = **QTM**

DATA = **DAT**

QASH = **QSH**

Kraken calls Bitcoin XBT, this is not an allowed input for pairs in Gunbot, use BTC instead.


> **Warning:** Take care when you want to trade pairs that cross-over. You will need to set `KEEP_QUOTE` for each pair to make sure you leave no pair unfunded.
>
> The issue is you only have one wallet for each coin in your exchange account. That results in a funds battle if you run pairs that cross each other. So for example, BTC-ETH and ETH-XMR are crossed. If `KEEP_QUOTE` is not set correctly, BTC-ETH will sell all your ETH, and leave ETH-XMR unfunded. 

#### Overrides

Settings made in a strategy are global and apply to all pairs configured to use that strategy. In case you want specific pairs to use different values for some parameters, you can override this per pair.

For example: 
Configuring a pair to use bb as strategy and override the MIN_VOLUME_TO_SELL value set in the bb strategy would look like this in config.js:

`"BTC-DASH": { "strategy": "bb", "enabled": true, "override": {"MIN_VOLUME_TO_SELL": 0.01}}`

By setting "enabled" to false, Gunbot will not cycle a pair until it is enabled again.

If you want to override settings for pairs using the GUI, add the desired parameters on the pairs page.

![modify-pair](https://user-images.githubusercontent.com/2372008/43892861-79f984a0-9bcd-11e8-81bc-367559ba353d.PNG)





## Strategy settings

The settings available for configuring strategies are different for each strategy. 
Detailed descriptions of all parameters can be found on the pages describing individual strategies.

  - [[About Gunbot strategies|About Gunbot strategies]]
  - [[ADX|ADX]]
  - [[ATRTS|ATRTS]]
  - [[Bollinger Bands|Bollinger Bands]]
  - [[Bollinger Bands (TA)|Bollinger Bands TA]]
  - [[EMAspread|EMAspread]] 
  - [[Emotionless|Emotionless]] 
  - [[Gain|Gain]]
  - [[Ichimoku|Ichimoku]] 
  - [[MACD|MACD]]
  - [[MACDH|MACDH]]
  - [[PingPong|PingPong]]
  - [[StepGain|StepGain]]
  - [[SMAcross|SMAcross]]
  - [[Trailing stop - stop limit|TSSL]]
  - [[Time series analysis|TSA]]
