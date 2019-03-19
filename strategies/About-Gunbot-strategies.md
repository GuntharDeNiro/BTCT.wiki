## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# About Gunbot strategies

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

A strategy in Gunbot is a collection of settings that can be assigned to one or more trading pairs. These pairs will then trade according to the assigned settings. The most important factors of a strategy are the buy and sell methods, these define the logic for buy and sell orders. 


Gunbot has 15 different methods for executing buy and sell orders. These can be freely combined, where one method is being used for buying and another for selling. 


Each method, and their variants for margin trading, has it's own wiki article describing the exact logic and explaining all available strategy parameters.


> **Contents:**
> 1. [Trading methods](#trading-methods)
> 2. [Protections](#protections)
> 3. [Using overrides](#using-overrides)
> 4. [Strategy naming](#strategy-naming)




## Trading methods

| Method      | Description (short)                      |
| ------------- | ---------------------------------------- |
| `ADX`        | [**Average Directional Index:**](ADX) uses the ADX indicator to trade only when trends are strong enough. |
| `ATRTS`        | [**Average True Range Trailing Stop:**](ATRTS) uses the ATR indicator to measure volatility changes and trade on a trailing stop. |
| `bb`          | [**Bollinger Bands:**](Bollinger-Bands) buy and sell at configurable points between the lower and upper Bollinger Bands. |
| `BBTA`          | [**Bollinger Bands (TA):**](Bollinger-Bands-TA) buy and sell after a reentry at configurable points between the lower and upper Bollinger Bands. |
| `EMASPREAD`          | [**EMA spread:**](EMAspread) uses the spread between slow and fast EMA to trade when price direction changes.  |
| `emotionless` | [**Emotionless:**](Emotionless) "just works" strategy. Hardly any configurable parameters. Perfect for novice traders. |
| `gain`        | [**Gain:**](Gain) buy at a percentage below EMA, sell when your set gain is reached. |
| `ichimoku`    | [**Ichimoku:**](Ichimoku) trading algorithm based on the Ichimoku cloud indicator. |
| `MACD`    | [**Moving average convergence/divergence:**](MACD) uses the MACD indicator to trade when momentum changes. |
| `MACDH`    | [**Moving average convergence/divergence histogram:**](MACDH) uses the MACD histogram to trade when momentum changes.  |
| `pp`          | [**Pingpong:**](PingPong) set a fixed buy and sell price, perfect for coins that stay within a predictable price range. |
| `stepgain`    | [**Stepgain:**](StepGain) like `gain` , but after hitting initial buy or sell level a trend watcher will check if prices will further decrease or increase - making sure to only buy or sell when the trend reverses. |
| `SMACROSS`    | [**Simple moving average cross:**](SMAcross) uses crossings of fast and slow SMA to trade when price direction changes. |
| `tsa`        | [**Time series analysis:**](TSA) tries to predict future prices and trades on predicted trend reversals. |
| `tssl`        | [**Trailing Stop / Stop Limit:**](TSSL) uses a moving range around market prices for buying and selling, trailing optimal buy and sell levels. |


**Keep in mind that not all combinations of buy/sell methods are a good match to use together with trailing or certain confirming indicators.**

For example using `MACD`, which triggers only in cycles where the MACD line crosses the signal line, together with Stochastic (in cross mode, which also only triggers in cycles with an indicator cross) as confirming indicator is a bad combination because both MACD and Stochastic must cross in the same cycle - very much reducing your opportunities for a trade.


## Protections

Indicator based sell methods generally have no protection against selling below break-even point. Some buy methods allow for pyramid buying. 

See the tables below for details about protections/constraints per method.

### Regular trading

<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Method</th><th>Allows for pyramid buying?</th><th>Protection against buying above EMA?</th><th>Protection against selling below break-even point?</th></tr></thead><tbody>
 <tr><td><code>ADX</code></td><td>no</td><td>no</td><td>optional</td></tr>
 <tr><td><code>ATRTS</code></td><td>no</td><td>no</td><td>yes</td></tr>
 <tr><td><code>bb</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>BBTA</code></td><td>no</td><td>no</td><td>optional</td></tr>
 <tr><td><code>EMASPREAD</code></td><td>no</td><td>no</td><td>optional</td></tr>
 <tr><td><code>emotionless</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>gain</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>ichimoku</code></td><td>no</td><td>no</td><td>optional</td></tr>
 <tr><td><code>MACD</code></td><td>yes</td><td>no</td><td>optional</td></tr>
 <tr><td><code>MACDH</code></td><td>yes</td><td>no</td><td>optional</td></tr>
 <tr><td><code>pp</code></td><td>no</td><td>no</td><td>optional</td></tr>
 <tr><td><code>SMACROSS</code></td><td>yes</td><td>no</td><td>optional</td></tr>
 <tr><td><code>stepgain</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>tsa</code></td><td>no</td><td>no</td><td>yes</td></tr>
 <tr><td><code>tssl</code></td><td>no</td><td>yes</td><td>yes</td></tr>
</tbody></table>


### Margin trading

<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Method</th><th>Requires <code>LONG_LEVEL</code> / <code>SHORT_LEVEL</code> confirmation?</th></tr></thead><tbody>
 <tr><td>ADX</td><td>no</td></tr>
 <tr><td>ATRTS</td><td>no</td></tr>
 <tr><td>bb</td><td>yes</td></tr>
 <tr><td>BBTA</td><td>no</td></tr>
 <tr><td>EMASPREAD</td><td>no</td></tr>
 <tr><td>emotionless</td><td>yes</td></tr>
 <tr><td>gain</td><td>yes</td></tr>
 <tr><td>ichimoku</td><td>no</td></tr>
 <tr><td>MACD</td><td>no</td></tr>
 <tr><td>MACDH</td><td>no</td></tr>
 <tr><td>pp</td><td>no</td></tr>
 <tr><td>SMACROSS</td><td>no</td></tr>
 <tr><td>stepgain</td><td>yes</td></tr>
 <tr><td>tsa</td><td>no</td></tr>
 <tr><td>tssl</td><td>yes</td></tr>
</tbody></table>




## Using overrides


Settings for strategies are global, and apply to all pairs that you set to run on this strategy. When you need to make changes in the strategy settings for individual pairs, you can configure this using overrides for these pairs.


On the pair level you can define exceptions for parts of a strategy. You could for example use a higher `TRADING_LIMIT` on a pair that you see particular potential in. The following example does just that.


```json
"BTC-ADA": {
	"strategy": "stepgain",
	"enabled": true,
	"override": {
                "TRADING_LIMIT": 9000.00,
                 }
```
*This example shows how the override looks in the config file. Overrides can also be added easily with the GUI.*

## Strategy naming

You can create multiple variants of the same strategy, and give them an own name. 

For example, you could save a second stepgain strategy under a different name - just make sure the `BUY_METHOD` and `SELL_METHOD` parameters matches one of the available strategies listed on top of this page.


```json
"Bullish-stepgain": {
	"BUY_METHOD": "stepgain",
	"SELL_METHOD": "stepgain",
	...
	}
```


The pair syntax to use this strategy would then look like:


```json
"BTC-ADA": {
	"strategy": "Bullish-stepgain",
	"enabled": true,
	"override": {  },
	}
```
*These examples show how this looks the config file. Creating strategies can be done easily with the GUI.*
