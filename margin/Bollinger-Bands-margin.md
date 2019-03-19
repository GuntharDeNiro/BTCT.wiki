## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Bollinger Bands (margin)

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

This page describes how margin trading on Bitmex works with the [[Bollinger Bands|Bollinger Bands]] strategy. The triggers for trades are slightly different than in the same strategy for regular trading. 


> **Contents:**
> 1. [How to work with this strategy](#how-to-work-with-this-strategy)
> 2. [Strategy parameters](#strategy-parameters)
> 3. [Margin settings](#margin-settings)
> 4. [Buy settings](#buy-settings)
> 5. [Sell settings](#sell-settings)
> 6. [Balance settings](#balance-settings)
> 7. [Indicator settings](#indicator-settings)
> 8. [Dollar cost avg settings](#dollar-cost-avg-settings)
> 9. [Reversal trading settings](#reversal-trading-settings)
> 10. [TrailMe settings](#trailme-settings)
> 11. [Misc settings](#misc-settings)
> 12. [Placeholders](#placeholders)



## How to work with this strategy

> Using <code>bb</code> (margin) is only meaningful with <code>MEAN_REVERSION</code> enabled. The info below assumes you have set this.

The expected behavior for margin trading with Gunbot is that it will open one position, either long or short, and close this position when the target is reached. When the stop is hit before profitably closing a trade, Gunbot will place a stop order at loss. After closing a position, Gunbot will again look to open a new long or short position. Gunbot will not add to existing open positions.

Please don't manually add to or reduce positions opened by Gunbot, unless you stop running Gunbot on this trading pair until you've closed this position.

The examples below show how the basic triggers for <code>bb</code> work. Additionally, you can use confirming indicators and settings like ROE trailing.


### Long

![image](https://user-images.githubusercontent.com/2372008/53409188-a4a08c80-39c0-11e9-8a8a-d5b8941985e4.png)

- A long position is opened when the ask price is below <code>LOW_BB</code> and <code>LONG_LEVEL</code>. In the example above <code>LOW_BB</code> would be set to 0, which represents the actual lower Bollinger Band. With different values you could set a target above (positive value) or below (negative value) the lower band.
- Position is closed when the desired <code>ROE</code> (return on equity) is reached. This is a percentage from the entry point, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>ROE</code>: 1. 
- A position is closed at loss when <code>STOP_LIMIT</code> is reached. This is a percentage from the entry point in the opposite direction of your profit target, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>STOP_LIMIT</code>: 1. 


### Short 

![image](https://user-images.githubusercontent.com/2372008/53412737-7162fb00-39ca-11e9-94d3-3963512f3a56.png)

- A short position is opened when the bid price is above <code>HIGH_BB</code> and <code>SHORT_LEVEL</code>. In the example above <code>HIGH_BB</code> would be set to 0, which represents the actual upper Bollinger Band. With different values you could set a target below (positive value) or above (negative value) the upper band.
- Position is closed when the desired <code>ROE</code> (return on equity) is reached. This is a percentage from the entry point, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>ROE</code>: 1. 
- A position is closed at loss when <code>STOP_LIMIT</code> is reached. This is a percentage from the entry point in the opposite direction of your profit target, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>STOP_LIMIT</code>: 1. 

## Strategy parameters

Following settings options are available for `bb` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `bb`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Margin settings

Margin settings control settings like leverage and the target for ROE.
These parameters are relevant when using `bb` as buy and/or sell method.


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
<td><h5><code>LONG_LEVEL</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the target for opening a long position at a percentage above the highest EMA.

When you set this to 1, buy orders will only be placed when the current price is at least 1% above the currently highest EMA.
</td>
</tr>
<tr>
<td><h5><code>SHORT_LEVEL</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the target for opening a short position at a percentage below the lowest EMA.

When you set this to 1, sell orders will only be placed when the current price is at least 1% below the currently lowest EMA.
</td>
</tr>
<tr>
<td><h5><code>ROE</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>This sets the target for closing a position. ROE is measured as a percentage from the opening rate of a position, leverage and fees are not taken into consideration.
</td>
</tr>
<tr>
<td><h5><code>LEVERAGE</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – between 0 and 100</strong></em>

<br>For margin trading only. Sets the leverage for opening any position. Setting 0 places the order with cross margin.
</td>
</tr>
<tr>
<td><h5><code>STOP_BUY</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical</strong></em>

<br>For margin trading only. Places a market stop order for a long position, at the same time as the position is opened.

When set to 1 and a long order is opened at a price of 100, a stop market order will be placed at 99.
</td>
</tr>
<tr>
<td><h5><code>STOP_SELL</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical</strong></em>

<br>For margin trading only. Places a market stop order for a short position, at the same time as the position is opened.

When set to 1 and a short order is opened at a price of 100, a stop market order will be placed at 101.
</td>
</tr>
<tr>
<td><h5><code>ROE_TRAILING</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing for ROE.</td>
</tr>
<tr>
<td><h5><code>ROE_LIMIT</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical – represent a percentage of ROE.</strong></em>

<br>This sets the range for ROE trailing. Setting a range of 5% at a ROE target of 1 would set an initial range between 0.95 and 1.05. As long as ROE keeps increasing, the range moves along with ROE. As soon as ROE start decreasing, the lower range gets frozen. A close order is placed when ROE crosses the lower limit.</td>
</tr>
<tr>
<td><h5><code>PRE_ORDER</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, limit orders will placed at a configurable rate beyond the best bid/ask price to get ahead of the order book.</td>
</tr>
<tr>
<td><h5><code>PRE_ORDER_GAP</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>Sets the gap between the best bid/ask price in the orderbook and the rate at which a limit order gets placed. Long orders are placed at ask + gap. Short orders are placed at bid - gap.

It is possible to use negative values, this will increase the chance of receiving maker fees.

Example when set to 1 and a buy signal occurs at an ask price of 100: a limit order gets placed at a rate of 101.
When set to -1 and a buy signal occurs at an ask price of 100: a limit order gets placed at a rate of 99.</td>
</tr>
<tr>
<td><h5><code>MEAN_REVERSION</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, the strategy follows a mean reversion way of trading, instead of trend following. 

This setting must be enabled to use <code>bb</code> as buy or sell method.

Long and short levels are reversed in this mode, long level is placed below EMA, short level is placed above EMA.</td>
</tr>
</tbody>
</table>


### Buy settings

Buy settings are the primary trigger for opening long positions.
These parameters control the execution of buy orders when using `bb` as buy method.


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


</tbody>
</table>



### Sell settings

Sell settings are the primary trigger for opening short positions.
These parameters control the execution of sell orders when using `bb` as sell method.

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


</tbody>
</table>




### Balance settings

[[Go to balance settings|balance settings]] 

### Indicator settings

#### Relevant indicators for trading with `bb`

These settings have a direct effect on trading with `bb`, this is where you configure how Bollinger Bands are calculated and at which distance from them orders should be placed. Additionally, `BUY_LEVEL` is dependant on EMA.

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
<td><h5><code>LOW_BB</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the target for buying. Negative values are allowed. The bot will buy when price hits the set percentage from the lower Bollinger Band and the price is below the entry point as defined by <code>BUY_LEVEL</code>.

When set to 0, the lower Bollinger Band is the target.
When set to 30, the target is 30% above the lower Bollinger Band - the upper band is at 100% from the lower band.
</td>
</tr>
<tr>
<td><h5><code>HIGH_BB</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the target for selling. Negative values are allowed. The bot will sell when price hits the set percentage from the upper Bollinger Band and <code>GAIN</code> is reached.

When set to 0, the upper Bollinger Band is the target (well, almost).
When set to 30, the target is 30% under the upper Bollinger Band - the lower band is at 100% from the upper band.
</td>
</tr>
<tr>
<td><h5><code>SMAPERIOD</code></h5></td>
<td>50</td>
<td><em><strong>Values: numerical – represents a number of candlesticks.</strong></em>

<br>This defines the number of periods used for calculating Bollinger Bands.</td>
</tr>
<tr>
<td><h5><code>STDV</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical (recommended: between 1.9 and 2.1) - represents a multiplier value used in the bollinger bands calculation.</strong></em>

<br>This value defines the multiplier used for calculating Bollinger Bands.</td>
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
</tbody>
</table>



#### Confirming indicators + advanced indicator settings

[[Go to confirming indicators|confirming indicators]] 



### Dollar cost avg settings

DCA is not intented to be used for margin trading.


### Reversal trading settings

RT is not intented to be used for margin trading.




### TrailMe settings

With margin trading, additional trailing only works when <code>MEAN_REVERSION</code> is enabled. 

Parameters to configure additional trailing for various types of orders.
Trailing works just like it does for the [[TSSL strategy|TSSL]], the difference being the starting point of trailing. 

Orders resulting from trailing are only placed when the main strategy criteria are met, and confirming indicators (if any) allow the order. All these conditions must occur in the same cycle.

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
| `BUY_LEVEL` | Placeholder. |
| `BUY_RANGE` | Placeholder. |
| `DISPLACEMENT` | Placeholder. |
| `DOUBLE_CHECK_GAIN` | Placeholder. |
| `FAST_SMA` | Placeholder. |
| `GAIN` | Placeholder. |
| `ICHIMOKU_PROTECTION` | Placeholder. |
| `KIJUN_BUY` | Placeholder. |
| `KIJUN_CLOSE` | Placeholder. |
| `KIJUN_PERIOD` | Placeholder. |
| `KIJUN_SELL` | Placeholder. |
| `KIJUN_STOP` | Placeholder. |
| `KUMO_BUY` | Placeholder. |
| `KUMO_CLOSE` | Placeholder. |
| `KUMO_SELL` | Placeholder. |
| `KUMO_SENTIMENTS` | Placeholder. |
| `KUMO_STOP` | Placeholder. |
| `MACD_LONG` | Placeholder. |
| `MACD_SHORT` | Placeholder. |
| `MACD_SIGNAL` | Placeholder. |
| `PP_BUY` | Placeholder. |
| `PP_SELL` | Placeholder. |
| `RENKO_ATR` | Placeholder. |
| `RENKO_BRICK_SIZE` | Placeholder. |
| `RENKO_PERIOD` | Placeholder. |
| `SELLLVL1` | Placeholder. |
| `SELLLVL2` | Placeholder. |
| `SELLLVL3` | Placeholder. |
| `SELLLVL` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `SENKOUSPAN_PERIOD` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `TAKE_BUY` | Placeholder. |
| `TBUY_RANGE` | Placeholder. |
| `TENKAN_BUY` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `TENKAN_SELL` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TP_PROFIT_ONLY` | Placeholder. |
| `TP_RANGE` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |