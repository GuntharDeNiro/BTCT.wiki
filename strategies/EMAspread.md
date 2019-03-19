## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# EMA spread

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

This strategy is based on [EMA](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average), enabling Gunbot to buy when prices start moving up - indicated by the spread between fast and slow EMA decreasing. Selling takes places when prices start moving down again, indicated by the spread decreasing again.


The spread is calculated each cycle by subtracting the lowest EMA value from the highest EMA. 


To refine this strategy, other indicators are available to be used as confirmation for both buying and selling. For example you could have Gunbot buy when the EMA spread starts decreasing and RSI is below 30.


> **Warning:**
> Gain protection is optional for this strategy. Be aware that this can lead to sell orders below your break-even point.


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

![emaspread](https://user-images.githubusercontent.com/2372008/47227785-f0647900-d3c3-11e8-9e93-f6b34007cf3e.PNG)
*Example of how trading with this strategy can perform. [Details and settings](https://www.tradingview.com/chart/ICXUSDT/mqrfoQWe-Emaspread-Gunbot-trading-strategy/)*



## How to work with this strategy

The infographic below describes what triggers trades with this strategy.

![emaspread](https://user-images.githubusercontent.com/2372008/41104585-01701d7e-6a6c-11e8-9a99-33432958ce73.PNG)



## Strategy parameters

Following settings options are available for `EMASPREAD` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `EMASPREAD`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Buy settings

Buy settings are the primary trigger for buy orders.
These parameters control the execution of buy orders when using `EMASPREAD` as buy method.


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

When set to 0.5, the initial trailing stop is set 0.5% above the entry point defined by <code>BUY_LEVEL</code>.
</tr>
<tr>
<td><h5><code>BUY_LEVEL</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets entry point for <code>TAKE_BUY</code> at a percentage below the lowest EMA.

When you set this to 1, the entry point will be set 1% below the currently lowest EMA.
</td>
</tr>
</tbody>
</table>



### Sell settings

Sell settings are the primary trigger for sell orders.
These parameters control the execution of sell orders when using `EMASPREAD` as sell method.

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

<br>Disable this to allow sell orders below the break-even point.</td>
</tr>
<tr>
<td><h5><code>GAIN</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>This sets the minimum target for selling when <code>DOUBLE_CHECK_GAIN</code> is enabled.
</td>
</tr>
</tbody>
</table>


### Balance settings

[[Go to balance settings|balance settings]] 


### Indicator settings

#### Relevant indicators for trading with `EMASPREAD`

These settings have a direct effect on trading with `EMASPREAD`.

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

<br>This sets the candlestick period used for trading, this affects all indicators within the strategy. Only use [[supported values|Candlestick-period#supported-period-values]].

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
<td><h5><code>EMAx</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical, represents a percentage.</strong></em>

<br>Sets the minimum percentage difference between EMA1 and EMA2 for <code>EMASPREAD</code>.

When set to 1, the spread must reach at least 1% before <code>EMASPREAD</code> can trigger a buy or sell.</td>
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

*Because this strategy trades in rounds where emaspread decreases in a specific cycle, it is not recommended to use additional trailing for normal buy and sell orders. Trades will only happen when both the trailing stop and strategy signal happen in the same round.*

[[Go to Trailme|Trailme]]  

### Misc settings

[[Go to misc settings|misc settings]] 

### Placeholders

The following parameters in <code>config.js</code> have no function for this strategy and act as placeholder.

| Parameter | Description |
| --------- | ------------ |
| `ATRX` | Placeholder. |
| `ATR_PERIOD` | Placeholder. |
| `BUYLVL1` | Placeholder. |
| `BUYLVL2` | Placeholder. |
| `BUYLVL3` | Placeholder. |
| `BUYLVL` | Placeholder. |
| `BUY_RANGE` | Placeholder. |
| `DISPLACEMENT` | Placeholder. |
| `EMASPREAD` | Placeholder. |
| `FAST_SMA` | Placeholder. |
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
| `SELLLVL1` | Placeholder. |
| `SELLLVL2` | Placeholder. |
| `SELLLVL3` | Placeholder. |
| `SELLLVL` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `SENKOUSPAN_PERIOD` | Placeholder. |
| `SHORT_LEVEL` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |