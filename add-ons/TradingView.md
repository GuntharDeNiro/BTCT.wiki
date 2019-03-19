## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# TradingView add-on

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

TradingView is the most active social network for traders and investors. TradingView allows users to create and share technical analysis and advanced trading strategies on their interactive charts. 

With the Gunbot TradingView add-on you can trade on alerts sent from custom strategies at Tradingview, completely managing your strategy at Tradingview. Gunbot receives trade signals by e-mail and trades accordingly.

> This is a paid add-on.


> **Contents:**
>
> 1. [Setup video](#setup-video)
> 2. [Tradingview settings](#tradingview-settings)
> 3. [Imap listener settings ](#imap-listener-settings)
> 4. [Alert message contents](#alert-message-contents)



### Setup video

Before you start setting up your alerts, you need:

- the IMAP data for the email address you receive alerts from TradingView on

- a Pro subscription at tradingview.com (works with trial too)



[Watch on YouTube](https://www.youtube.com/watch?v=H2EybuYxc3Y)

[Script used in example: Finn's Microprofit Strategy](https://gunthy.org/forum/index.php/topic,1548.0.html)



### Tradingview settings

To run Gunbot with the TradingView add-on, the following are the only relevant settings. Normal Gunbot strategy and pair settings are not relevant and not used unless <code>TV_GB</code> is enabled. 

**Be sure to add one pair for the exchange you want to run TV on (this can be any pair, it will not be used by the add-on)!**

Trading limits for buy orders are set in the configuration settings, optionally you can override these by specifying the trading limit in the alert message contents.



Orders placed by the TradingView add-on are placed as market orders.



<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><h5><code>TV_GAIN</code></h5></td>
<td>0.6</td>
<td><strong><em>Values: numerical – represent a percentage.</strong></em> 

<br>Set a minimum gain in % that trades initiated by Tradingview must comply to when <code>TV_PROTECTION</code> is enabled. 

When Tradingview sell alerts are sent that would have a lower gain than this value, Gunbot will not place the order. Use this to prevent selling at loss.</td>
</tr>
<tr class="even">
<td><h5><code>TV_TRADING_LIMIT_BUY</code></h5></td>
<td>0.002</td>
<td><strong><em>Values: numerical – represents an amount in base currency.</strong></em> 

<br>This value defines the trading limit for each buy order placed through the add-on. 

The default value of 0.002 would place maximum orders of 0.002 BTC when used on a BTC_x pair.

When not using <code>TV_PYRAMID</code>, a sell alert will place a sell order for the full quote balance held.

<blockquote>Bitmex: enter the desired number of contracts.</blockquote>
</td>
</tr>
<tr class="odd">
<td><h5><code>TV_TRADING_LIMIT_BUY_PYRAMID</code></h5></td>
<td>0.002</td>
<td><strong><em>Values: numerical – represents an amount in base currency.</strong></em> 

<br>This value defines the trading limit for each pyramid buy order placed through the add-on. 

The default value of 0.002 would place maximum orders of 0.002 BTC when used on a BTC_x pair.

<blockquote>Bitmex: enter the desired number of contracts.</blockquote></td>
</tr>
<tr class="even">
<td><h5><code>TV_PYRAMID</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>Setting this value to true enables pyramid trading, the amount for each pyramid order is defined by <code>TV_TRADING_LIMIT_SELL</code> or <code>TV_TRADING_LIMIT_BUY_PYRAMID</code>.</td>
</tr>
<tr class="even">
<td><h5><code>TV_TRADING_LIMIT_SELL</code></h5></td>
<td>0.002</td>
<td><strong><em>Values: numerical – represents an amount in base currency.</strong></em> 

<br>This value defines the trading limit for sell orders when <code>TV_PYRAMID</code> is enabled.

The default value of 0.002 would place maximum orders of 0.002 BTC when used on a BTC_x pair.

<blockquote>Bitmex: enter the desired number of contracts.</blockquote></td>
</tr>
<tr class="odd">
<td><h5><code>TV_PROTECTION</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>When set to true Gunbot will check there is an overall profit before selling, as specified in <code>TV_GAIN</code>. 

When set to false, Gunbot will execute all TradingView alerts without interfering with a custom strategy.</td>
</tr>
<tr class="even">
<td><h5><code>TV_STOPLOSS_PERCENTAGE</code></h5></td>
<td>60</td>
<td><strong><em>Values: numerical – represents a percentage.</strong></em> 

<br>Percentage below average bought price at which a sell signal should override TV_PROTECTION and sell in a stop-loss manner.</td>
</tr>
<tr class="odd">
<td><h5><code>TV_TRADING_LIMIT_CAP</code></h5></td>
<td>0.002</td>
<td><strong><em>Values: numerical – represents an amount in base currency.</strong></em> 

<br>The maximum amount of base currency to be invested in a pair.

<blockquote>Bitmex: enter the desired number of contracts.</blockquote></td>
</tr>
<tr class="even">
<td><h5><code>RETRY_TV_ORDER</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>Enable this when you have problems receiving multiple alerts. Gunbot will retry processing orders for 15 minutes until the order expires.</td>
</tr>
<tr class="odd">
<td><h5><code>TV_TRADING_LIMIT_ALLIN</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>When set to true, each buy order will use all available base currency balance.</td>
</tr>
<tr class="even">
<td><h5><code>TV_MVTS</code></h5></td>
<td>0.001</td>
<td><strong><em>Values: numerical – represents the total value of a coins holdings in base currency.</strong></em> 

<br>Sets a threshold for sell orders, If you own less than the set amount, sell orders will not be placed and the bot goes into buying mode again.</td>
</tr>
<tr>
<td><h5><code>TV_GB</code></h5></td>
<td>false</td>
<td><strong><em>Values: true or false.</strong></em> 

<br>Enable this to run Gunbot strategies simultaneously with the TradingView add-on. This way buying and selling with Gunbot strategies or TradingView alerts can be mixed.

The IMAP listener needs to be enabled to use this option.</td>
</tr>
<tr>
<td><h5><code>TV_LEVERAGE</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – between 0 and 100</strong></em>

<br>For margin trading at Bitmex only. Sets the leverage for opening any position. Setting 0 places the order with cross margin.
</td>
</tr>
</tbody>
</table>




## Imap listener settings 

You need the IMAP settings to configure Gunbot to listen to TradingView signals, which will arrive by e-mail.



<table>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Default Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><h5><code>enabled</code></h5></td>
<td>false</td>
<td>Set this to true to enable the Tradingview plugin. You need to acquire a licence for this.</td>
</tr>
<tr class="even">
<td><h5><code>authorized_froms</code></h5></td>
<td>[&quot;<a href="mailto:noreply@tradingview.com">noreply@tradingview.com</a>&quot;]</td>
<td>Sets the email addresses that should be processed for incoming alerts. Make sure that the alert message in contained in the email subject.

<br>Multiple address are possible if you enter them like this: "email-1@mail.com","email-2@mail.com"</td>
</tr>
<tr class="odd">
<td><h5><code>user</code></h5></td>
<td>YOUREMAIL</td>
<td>Set your own email address here. This address listens for mails from Tradingview.</td>
</tr>
<tr class="even">
<td><h5><code>password</code></h5></td>
<td>YOURPASSWORD</td>
<td>Input the password for your own email address.</td>
</tr>
<tr class="odd">
<td><h5><code>host</code></h5></td>
<td>imap.gmail.com</td>
<td>The address of the IMAP server that the plugin needs to connect to.</td>
</tr>
<tr class="even">
<td><h5><code>port</code></h5></td>
<td>993</td>
<td>The port number for the IMAP server.</td>
</tr>
<tr class="odd">
<td><h5><code>tls</code></h5></td>
<td>true</td>
<td>Defines if TLS encryption is used for the IMAP connection.</td>
</tr>
<tr class="even">
<td><h5><code>rejectUnauthorized</code></h5></td>
<td>false</td>
<td></td>
</tr>
</tbody>
</table>



## Alert message contents

The alerts messages have to be in the following format in order for Gunbot to act on them. Alerts follow the same standardized pair syntax that also apply for normal Gunbot usage. 

*Replace <code>EXCHANGE</code> with the name of your exchange.*



### For all exchanges

- BUY_EXCHANGE_BTC-ETH would buy ETH using BTC	
- BUY_EXCHANGE_BTC-ETH_0.1 would buy ETH using BTC with a trading limit of 0.1 BTC	
- SELL_EXCHANGE_USDT-BTC would sell BTC for USDT
- STOPLOSS_EXCHANGE_BTC-PIVX would sell PIVX for BTC if stoploss is triggered



### Alerts for margin trading, supported on Bitmex, Kraken, Poloniex, Huobi and Bitfinex

- SHORT_EXCHANGE_BTC-ETH would send a short order for BTC-ETH
- LONG_EXCHANGE_BTC-ETH would send a long order for BTC-ETH
- LONG_EXCHANGE_BTC-ETH_0.1 would send a long order for BTC-ETH with a trading limit of 0.1 BTC
- CLOSE_EXCHANGE_BTC-ETH closes an open margin position

### To close positions at Bitfinex, use the following alerts

- CLOSELONG_BITFINEX_USD-BTC
- CLOSESHORT_BITFINEX_USD-BTC

Trading limits can only be specifically defined in buy/long/short alerts, for other alerts or buy/long/short alerts without specified amounts, the limits as set in your TradingView settings apply.

