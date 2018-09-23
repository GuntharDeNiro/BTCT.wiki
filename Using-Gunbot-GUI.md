# Using Gunbot GUI

Gunbot GUI is a browser based interface for Gunbot. You can completely manage Gunbot settings through the GUI, as well as monitor your trades and trading performance. 

The GUI can be accessed from the local system Gunbot runs on, or from machines outside your local network when your firewall allows for external traffic.

> While the GUI allows for every kind of configuration change, advanced users can also manually edit <code>config.js</code> and use Gunbot GUI for monitoring. Every setting change made in the GUI is reflected in <code>config.js</code> and vice versa. 


> **Contents:**
>
> 1. [Connect to exchanges](#connect-to-exchanges)
> 2. [Starting and stopping the bot core](#starting-and-stopping-the-bot-core)
> 3. [Bot settings](#bot-settings)
> 4. [Telegram notification settings](#telegram-notification-settings)
> 5. [TradingView add-on settings](#tradingview-add-on-settings)
> 6. [Strategy configurator](#strategy-configurator)
> 7. [Trading pairs](#trading-pairs)
> 8. [Dashboard](#dashboard)
> 9. [Charts](#charts)



## Connect to exchanges

On **Settings > Trading > Exchanges** you can manage your exchange connections. 

![exchanges](https://user-images.githubusercontent.com/2372008/43892707-fac5ac72-9bcc-11e8-8ee7-b563336e6d00.PNG)

You can use Gunbot to trade on multiple exchange simultaneously. Trading pairs for the connected exchange are processed in parallel.

To connect to a new exchange, select your exchange and fill in all the fields for this exchange.

- **Master Key:** the API key registered to be used with Gunbot. This key may have read only access as long as you use a different Key for actual trading.
- **Master Secret:** The API secret for the Master Key.
- **Key:** The API key used for trading, can be the same as Master Key. This key must exist in the same exchange account as the Master Key.
- **Secret:** The API secret for the Key.
- **Delay:** The delay factor (in seconds) for processing pairs on this exchange. Setting this to 10 should work in almost all cases, you can lower it later to speed up pair processing after you've verified that everything works.


## Starting and stopping the bot core

Use the **Start bot core** button on the **Setting** page to start trading. A few seconds after starting the bot core you can start monitoring Gunbot on the dashboard. 

![start-core](https://user-images.githubusercontent.com/2372008/43893102-2390f444-9bce-11e8-9b76-4d451458022b.PNG)

While the bot core is running, every setting changed is applied immediately. 

Because settings are applied immediately, make sure to stop the bot core in certain situations. 

For example when adding a new pair with overrides, because otherwise Gunbot will first start trading that pair without overrides until you add them.


## Bot settings

On **Settings > Preferences > Bot Settings** you can modify settings for the bot core. These settings are global and affect every running trading pair.

![bot-settings](https://user-images.githubusercontent.com/2372008/43892730-101d116e-9bcd-11e8-94c2-55ba8ec4e045.PNG)


[[Detailed documentation for bot settings|Gunbot-settings#bot-settings]]



## Telegram notification settings

Gunbot can send notifications via Telegram for each trade it places. You can enable this on **Settings > Preferences > Telegram**.

![telegram-settings](https://user-images.githubusercontent.com/2372008/43892785-375dc156-9bcd-11e8-861d-d44883bbbf7e.PNG)

[[Detailed documentation and instructions for creating a Telegram bot|Gunbot-settings#telegram-settings-part-of-bot-section]]

Please be aware that you cannot run two Gunbot instances using the same Telegram bot.

## TradingView add-on settings

The TradingView add-on can be used to let Gunbot execute trading alerts sent by tradingview.com via email. 

You'll need to connect Gunbot to an IMAP mailserver to listen to incoming emails from TradingView.

On **Settings > Preferences > Imap Listener** you can connect to your mailserver. 

![imap-settings](https://user-images.githubusercontent.com/2372008/43892808-4546d942-9bcd-11e8-943b-7f67a8face3c.PNG)

As soon as the IMAP listener is enabled, Gunbot will only process incoming alerts from TradingView that arrive in the connected mailbox.

[[Detailed documentation for the IMAP listener|Gunbot-settings#imap-listener-settings-for-tradingview-plugin]]

To configure how incoming alerts are handled, go to **Settings > Preferences > TradingView**.

![tv-settings](https://user-images.githubusercontent.com/2372008/43892815-4d5c209c-9bcd-11e8-8a4b-fa2027c7ca9b.PNG)

[[Detailed documentation for the TradingView add-on|TradingView]]


## Strategy configurator

A strategy in Gunbot is a collection of settings that can be assigned to one or more trading pairs. These pairs will then trade according to the assigned settings.

On **Settings > Strategies > Strategy Configurator** you can view and modify strategy presets, or create your own custom strategies.

### Create a new strategy

![add-strategy](https://user-images.githubusercontent.com/2372008/43892825-5a1a1ee2-9bcd-11e8-9818-319720371902.PNG)

Set a nickname for your strategy (this can be anything you want), and select the main methods for buying and selling. Hit the **Create** button to save the new strategy.

### Modify an existing strategy

![modify-strategy](https://user-images.githubusercontent.com/2372008/43892831-6046b10e-9bcd-11e8-9f8f-aa48c0d123e4.PNG)

Click on a strategy nickname to edit its settings. 

![modify-strategy](https://user-images.githubusercontent.com/2372008/43892885-88b0c5bc-9bcd-11e8-9934-7b20e8108e97.PNG)


Make sure to read up on [[Gunbot strategies|About-Gunbot-strategies]] before you start trading. 

On the strategy pages you can find detailed explanations for each buy and sell method, as well as documentation for all available strategy parameters.


## Trading pairs

To configure which trading pairs Gunbot should trade, go to **Settings > Trading > Trading Pairs**.

### Manage trading pairs

![add-pair](https://user-images.githubusercontent.com/2372008/43892851-6f5be43e-9bcd-11e8-911d-eb02e2aff0ed.PNG)


Gunbot uses a standardized format for entering trading pairs, this allows you to use the same syntax for all exchanges you might use. 

The format is: BASECOIN-QUOTECOIN, where the base coin is the one used to buy another asset.

[[More information about pair names|Gunbot-settings#pairs]]

To start trading on a new pair, just enter the pair name, pick the exchange and strategy and hit the **Add** button. 

When you want to (temporatily) stop trading a pair, use the **Enabled** toggle.

### Override settings

Overrides are pair specific settings, overruling the assigned strategy. 

![modify-pair](https://user-images.githubusercontent.com/2372008/43892861-79f984a0-9bcd-11e8-81bc-367559ba353d.PNG)

You can use this, for example, to set a different <code>TRADING_LIMIT</code> for a specific pair. 

When adding overrides, make sure to enter the exact parameter names as listed on the [[Gunbot strategies|About-Gunbot-strategies]] pages. 



## Dashboard

The dashboard shows information on all of your exchange accounts that Gunbot is connected with and is actively processing trading pairs on.

![dashboard](https://user-images.githubusercontent.com/2372008/43892900-95263bd8-9bcd-11e8-8723-967fb51e222b.png)

### Portfolio value

The portfolio value shows the value of your complete portfolio in various base currencies. This includes all holdings on exchange accounts that Gunbot is actively trading on.

### Wallet balances

Under wallet balances you get an overview of all your holdings for your exchange accounts that Gunbot is connected with and is actively processing trading pairs on. This includes balances for coins you are not currently trading.

### Recent trades

The recent trades overview shows a complete list of recent trades for all exchange accounts that Gunbot is actively trading on. 

### Pair summary

The pair summaries show the most important info for each active trading pair. For example:
- recent activity
- targets
- a real time chart


## Charts

The charts page shows a detailed overview for each active trading pair, this includes a lot of the data Gunbot works with. 

![charts](https://user-images.githubusercontent.com/2372008/43892916-a3c169b0-9bcd-11e8-878c-8010975df760.png)

Charts are shown in realtime by default, as soon as you start moving around in a chart it is no longer automatically updated. Click the yellow **Realtime** dot to reset the chart to it's default settings.

Be aware that indicators shown in charts are calculated with the same data Gunbot works with, however they will not (yet) always match how the Gunbot core calculates them, as indicator settings are not reflected in the charts.

### Core checks

Core checks give information about the current status of a trading pair. For example, this is where you an see if a pair is currently performing reversal trading.

![core-checks](https://user-images.githubusercontent.com/2372008/43892929-b1273d28-9bcd-11e8-9158-ca505aae5736.PNG)

[[More information about core checks|logs#trading-checks]]

### Trailing details

When you use any kind of trailing, this is where you can see the current trailing limits. 

![tssl-info](https://user-images.githubusercontent.com/2372008/43892934-b704c7d8-9bcd-11e8-80bc-adaabe228950.PNG)


Every kind of trailing is always calculated, this is the reason you might see some data here for trailing types not currently in use. 

### Profit and loss statistics

On the **PNL** section you'll find per pair trading statistics for various timeframes and types of trading.

![pnl-stats](https://user-images.githubusercontent.com/2372008/43892954-be6479ce-9bcd-11e8-82f6-656978b38e6a.PNG)

[[More details about profit and loss statistics|logs#profitloss]]

### Manual trading

You can place manual orders right from the charts page. 

Gunbot is designed with incidental manual trading in mind: when you buy multiple times, Gunbot will calculate the average bought price and uses that for calculating an exit point. When you manually sell all your balance for a coin, Gunbot will go into buying mode.

Be aware that settings for [[automatically canceling|Gunbot-settings#cancel_orders_enabled]] orders also apply to manually placed orders.









