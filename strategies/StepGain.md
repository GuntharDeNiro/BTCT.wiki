## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Stepgain

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

> [Info on EMA](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average)

Stepgain follows the markets prices and trend, and buys or sells as soon as the trend reverses. Assuming a trend reversal (from downtrend to uptrend) usually takes place close to the bottom of a price movement, this allows you to buy shortly after a price bottomed. Similarly, selling takes place when an uptrend turns into a downtrend. 


Buying with Stepgain is based on [EMA](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average), enabling Gunbot to start looking for a trend reversal after a set percentage below the lowest EMA is reached.


Trends are calculated automatically by XTrend and are visible in your logs. XTrend results can vary depending on your setting for `PERIOD`. Using XTrend is optional, you can also have stepgain trigger purely on price reversals above/below the configured level.


You can optionally use indicators like RSI or Stochastic as confirmation to only buy or sell when both a trend reversal and a specific indicator level occur.



> **Contents:**
> 1. [Trading example](#trading-example)
> 2. [How to work with this strategy](#how-to-work-with-this-strategy)
> 3. [Strategy parameters](#strategy-parameters)
> 4. [Buy settings](#buy-settings)
> 5. [Sell settings](#sell-settings)
> 6. [Balance settings](#balance-settings)
> 7. [Indicator settings](#indicator-settings)
> 8. [Dollar cost avg settings](#dollar-cost-avg-settings)
> 9. [Reversal trading settings](#reversal-trading-settings)
> 10. [TrailMe settings](#trailme-settings)
> 11. [Misc settings](#misc-settings)
> 12. [Placeholders](#placeholders)


## Trading example

![stepgain](https://user-images.githubusercontent.com/2372008/47218318-a66f9900-d3ab-11e8-858c-e4d2959a7371.PNG)
*Example of how trading with the stepgain strategy can perform. [Details and settings](https://www.tradingview.com/chart/XLMBTC/SxHYdOCD-Stepgain-Gunbot-trading-strategy/)*



## How to work with this strategy

The infographic below describes what triggers trades with this strategy.

![stepgain](https://user-images.githubusercontent.com/2372008/40718216-8e63121c-640f-11e8-917d-719104990195.PNG)

*In this example both BUYLVL and SELLLVL would be set to 2. A change of price movement direction is assumed a trend reversal in this example, in reality not every change of price direction will be considered a trend reversal because the strenght of the trend is considered as well.*


>[Stepgain tuner (thanks @allanster!)](https://gunthy.org/forum/index.php/topic,1788.0.html)




## Strategy parameters

Following settings options are available for `stepgain` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `stepgain`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Buy settings

Buy settings are the primary trigger for buy orders.
These parameters control the execution of buy orders when using `stepgain` as buy method.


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
<td><h5><code>BUYLVL</code></h5></td>
<td>1</td>
<td><em><strong>Values: 1 / 2 / 3 – represents steps.</strong></em>

<br>This sets which step should be considered for buying:

1: Buy when price drops below <code>BUYLVL1</code> and the trend reverses or price hits <code>BUYLVL2</code>. 

2: Buy when price drops below <code>BUYLVL2</code> and the trend reverses or price hits <code>BUYLVL3</code>. 

3: Buy when price drops below <code>BUYLVL3</code> and the trend reverses.
</td>
<tr>
<td><h5><code>BUYLVL1</code></h5></td>
<td>0.6</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the first level below the lowest EMA to be considered for buying. Only used when <code>BUYLVL</code> is set to 1.

When set to 1, this means that the price needs to be at least 1 percent below the lowest EMA.
</td>
</tr>
<tr>
<td><h5><code>BUYLVL2</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the second level below the lowest EMA to be considered for buying. Used when <code>BUYLVL</code> is set to 1 or 2.

When set to 2, this means that the price needs to be at least 2 percent below the lowest EMA.
</td>
</tr>
<tr>
<td><h5><code>BUYLVL3</code></h5></td>
<td>70</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the third level below the lowest EMA to be considered for buying. Used when <code>BUYLVL</code> is set to 2 or 3.

When set to 10, this means that the price needs to be at least 10 percent below the lowest EMA.
</td>
</tr>
<tr>
<td><h5><code>BUY_ENABLED</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to false to prevent Gunbot from placing buy orders. Affects all types of buy orders.
</td>
</tr>
<tr>
<td><h5><code>NBA</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical, represents a percentage</strong></em>

<br>"Never Buy Above". Use this to only allow buy orders below the last sell rate. This sets minimum percentage difference between the last sell order and the next buy. The default setting of 0 disables this option.

When set to 1, Gunbot will only place a buy order when the strategy buy criteria meet and price is at least 1% below the last sell price.
</td>
</tr>
<tr>
<td><h5><code>TAKE_BUY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>With this setting enabled, Gunbot will try to take any buy chance between the strategy entry point and your setting for <code>TBUY_RANGE</code>. 

As soon as the ask price drops below the upper border of this range (called "Take Buy"), it will trail down with a range of <code>TBUY_RANGE</code> and place a buy order as soon as the ask price crosses up "Take Buy". Confirming indicators in use are respected.

Normal strategy buy orders are still possible while using <code>TAKE_BUY</code>.

This option should not be used together with reversal trading.
</td>
</tr>

<tr>
<td><h5><code>TBUY_RANGE</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>This sets the buy range for <code>TAKE_BUY</code>. 

When set to 0.5, the initial trailing stop is set 0.5% above the entry point defined by <code>BUY_LVL</code>.
</tr>
</tbody>
</table>


### Sell settings

Sell settings are the primary trigger for sell orders.
These parameters control the execution of sell orders when using `stepgain` as sell method.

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
<td><h5><code>SELLLVL</code></h5></td>
<td>1</td>
<td><em><strong>Values: 1 / 2 / 3 – represents steps.</strong></em>

<br>This sets which step should be considered for selling:

1: Sell when price rises above <code>SELLLVL1</code> and the trend reverses or price hits <code>SELLLVL2</code>. 

2: Sell when price rises above <code>SELLLVL2</code> and the trend reverses or price hits <code>SELLLVL3</code>. 

3: Sell when price rises above <code>SELLLVL3</code> and the trend reverses.
</td>
<tr>
<td><h5><code>SELLLVL1</code></h5></td>
<td>0.6</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the first level above the break-even point to be considered for selling. Only used when <code>SELLLVL</code> is set to 1.

When set to 1, this means that the price needs to be at least 1 percent above the average bought price.
</td>
</tr>
<tr>
<td><h5><code>SELLLVL2</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the second level above the break-even point to be considered for selling. Used when <code>SELLLVL</code> is set to 1 or 2.

When set to 2, this means that the price needs to be at least 2 percent above the average bought price.
</td>
</tr>
<tr>
<td><h5><code>SELLLVL3</code></h5></td>
<td>70</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the third level above the break-even point to be considered for selling. Used when <code>SELLLVL</code> is set to 2 or 3.

When set to 10, this means that the price needs to be at least 10 percent above the average bought price.
</td>
</tr>
<tr>
<td><h5><code>SELL_ENABLED</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to false to prevent Gunbot from placing sell orders. Affects all types of sell orders.</td>
</tr>
<tr>
<td><h5><code>TAKE_PROFIT</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>With this setting enabled, Gunbot will try to take any possible profit between the break-even point and your strategy exit point. This can be useful, for example, on days where the markets move very slowly.

It works by trailing prices upwards between the break-even point and the strategy exit point, with a configurable range for trailing: <code>TP_RANGE</code>. A sell order will be placed when the trailing stop limit is hit or strategy sell conditions are reached. Confirming indicators in use are respected.

Sells at minimal loss are possible when using <code>TAKE_PROFIT</code>, acting as a sort of mini stop loss.

This option should not be used together with reversal trading and <code>DOUBLE_CHECK_GAIN</code></td>
</tr>
<tr>
<td><h5><code>TP_RANGE</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>This sets the sell range for <code>TAKE_PROFIT</code>. 

When set to 0.5, the initial trailing stop is set 0.5% below the break-even point.</code>
</tr>
<tr>
<td><h5><code>TP_PROFIT_ONLY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to only allow sell orders above the break-even point.</td>
</tr>
<tr>
<td><h5><code>DOUBLE_CHECK_GAIN</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>This is an extra check that looks at your recent trading history to verify <code>SELLLVL</code> will be reached before placing a sell order.
</td>
</tr>
</tbody>
</table>




### Balance settings

[[Go to balance settings|balance settings]] 


### Indicator settings

#### Relevant indicators for buying with `stepgain`

These settings have a direct effect on buying with `stepgain`, because `BUY_LEVEL` is dependant on EMA.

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
<td><h5><code>PERIOD</code></h5></td>
<td>15</td>
<td><em><strong>Values: numerical– represents candlestick size in minutes.</strong></em> 

<br>This sets the candlestick period used for trading, this affects all indicators within the strategy and the <code>BUY_LEVEL</code>. Only use [[supported values|Candlestick-period#supported-period-values]].

Setting a short period allows you to trade on shorter trends, but be aware that these will be noisier than longer periods. 
</td>
</tr>
<tr>
<td><h5><code>EMA1</code></h5></td>
<td>16</td>
<td><em><strong>Values: numerical – represents a number of candlesticks.</strong></em>

<br>Set this to the amount of candlesticks you want to use for your slow EMA. The closing price for each candle is used in the slow EMA calculation. 

For example: when you set <code>PERIOD</code> to 5, and want to use 2h for slow EMA – you need to set <code>EMA1</code> to 24 (24 * 5 mins).
</td>
</tr>
<tr>
<td><h5><code>EMA2</code></h5></td>
<td>8</td>
<td><em><strong>Values: numerical – represents a number of candlesticks.</strong></em>

<br>Set this to the amount of candlesticks you want to use for your fast EMA. The closing price for each candle is used in the fast EMA calculation. 

For example: when you set <code>PERIOD</code> to 5, and want to use 1h for fast EMA – you need to set <code>EMA2</code> to 12 (12 * 5 mins).</td>
</tr>
<tr>
<td><h5><code>XTREND_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em> 

<br>Disable this to use stepgain the legacy way: act on price reversals only - not considering XTrend.

When disabled, stepgain will trade when a price reversal above/below the set level happens. When enabled, stepgain will trade when a price reversal above/below the set level happens and the direction of the trend is confirmed by XTrend.
</td>
</tr>
</tbody>
</table>



#### Confirming indicators + advanced indicator settings

[[Go to confirming indicators|confirming indicators]] 






### Dollar cost avg settings

[[Go to Dollar cost avg (DCA)|Double up]]

### Reversal trading settings

[[Go to reversal trading|Reversal-trading]]



### TrailMe settings

Parameters to configure additional trailing for various types of orders.
Trailing works just like it does for the [[TSSL strategy|TSSL]], the difference being the starting point of trailing. 

Orders resulting from trailing are only placed when the main strategy criteria are met, and confirming indicators (if any) allow the order. All these conditions must occur in the same cycle.

*Because <code>stepgain</code> trades when trends reverse, it is not recommended to use additional trailing for normal buy or sell orders.*

[[Go to Trailme|Trailme]]  

### Misc settings

[[Go to misc settings|misc settings]] 

### Placeholders

The following parameters in <code>config.js</code> have no function for this strategy and act as placeholder.

| Parameter | Description |
| --------- | ------------ |
| `ATRX` | Placeholder. |
| `ATR_PERIOD` | Placeholder. |
| `BUY_LEVEL` | Placeholder. |
| `BUY_RANGE` | Placeholder. |
| `DISPLACEMENT` | Placeholder. |
| `FAST_SMA` | Placeholder. |
| `GAIN` | Placeholder. |
| `HIGH_BB` | Placeholder. |
| `KIJUN_CLOSE` | Placeholder. |
| `KIJUN_PERIOD` | Placeholder. |
| `KIJUN_STOP` | Placeholder. |
| `KUMO_CLOSE` | Placeholder. |
| `KUMO_SENTIMENTS` | Placeholder. |
| `KUMO_STOP` | Placeholder. |
| `LEVERAGE` | Placeholder. |
| `LONG_LEVEL` | Placeholder. |
| `LOW_BB` | Placeholder. |
| `MACD_LONG` | Placeholder. |
| `MACD_SHORT` | Placeholder. |
| `MACD_SIGNAL` | Placeholder. |
| `MAKER_FEES` | Placeholder. |
| `MEAN_REVERSION` | Placeholder. |
| `PP_BUY` | Placeholder. |
| `PP_SELL` | Placeholder. |
| `PRE_ORDER_GAP` | Placeholder. |
| `PRE_ORDER` | Placeholder. |
| `RENKO_ATR` | Placeholder. |
| `RENKO_BRICK_SIZE` | Placeholder. |
| `RENKO_PERIOD` | Placeholder. |
| `ROE_CLOSE` | Placeholder. |
| `ROE_LIMIT` | Placeholder. |
| `ROE_TRAILING` | Placeholder. |
| `ROE` | Placeholder. |
| `RT_BUY_LEVEL` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `SENKOUSPAN_PERIOD` | Placeholder. |
| `SHORT_LEVEL` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |




