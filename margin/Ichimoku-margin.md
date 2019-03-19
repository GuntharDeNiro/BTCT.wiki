## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)

# Ichimoku (margin)

This page describes how margin trading on Bitmex works with the [[ichimoku|Ichimoku]] strategy. The triggers for trades are slightly different than in the same strategy for regular trading. 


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

The expected behavior for margin trading with Gunbot is that it will open one position, either long or short, and close this position when the target is reached. When the stop is hit before profitably closing a trade, Gunbot will place a stop order at loss. After closing a position, Gunbot will again look to open a new long or short position. Gunbot will not add to existing open positions.

Please don't manually add to or reduce positions opened by Gunbot, unless you stop running Gunbot on this trading pair until you've closed this position.

For this strategy it is recommended to use an additional momentum indicator to confirm long and short entries.

### Long / Buy
Before a long position is opened, one of the following conditions must occur to put Gunbot on "long alert":
1. The current candle crosses over Kumo. This means that all of open, close, high and low must be above Kumo.
2. Tenkan-sen crosses over Kijun-sen, above Kumo.

A long position is then opened when both of the following confirmations happens in a later cycle, they do not have to happen in the same cycle:
1. Chikou-span crosses over the "past Kumo" (Kumo value of x periods ago, defined by <code>DISPLACEMENT</code>).
2. The "future Kumo" is bullish/green (Kumo value of x periods in the future, defined by <code>DISPLACEMENT</code>).

### Short / Sell
Before a short position is opened, one of the following conditions must occur to put Gunbot on "short alert":
1. The current candle crosses below Kumo. This means that all of open, close, high and low must be below Kumo.
2. Tenkan-sen crosses under Kijun-sen, below Kumo.

A short position is then opened when both of the following confirmations happens in a later cycle, they do not have to happen in the same cycle:
1. Chikou-span crosses under the "past Kumo" (Kumo value of x periods ago, defined by <code>DISPLACEMENT</code>).
2. The "future Kumo" is bearish/red (Kumo value of x periods in the future, defined by <code>DISPLACEMENT</code>).

### Close 
A long position is closed when the current candle crosses under Tenkan-sen, Kijun-sen or Kumo. This means that all of open, close, high and low must be below the selected item. Alternatively, you can set a ROE target for closing a position.

A short position is closed when the current candle crosses over Tenkan-sen, Kijun-sen or Kumo. This means that all of open, close, high and low must be above the selected item. Alternatively, you can set a ROE target for closing a position.

You can configure which of the three items is used for closing a position, with <code>TENKAN_CLOSE</code>, <code>KIJUN_CLOSE</code>, <code>KUMO_CLOSE</code> or <code>ROE_CLOSE</code>. If multiple of these parameters are set to true, the first of which occurs will close the position.


### Stop
A long position is stopped when the current candle crosses under Tenkan-sen, Kijun-sen or Kumo. This means that all of open, close, high and low must be above the selected item. 

A short position is stopped when the current candle crosses over Tenkan-sen, Kijun-sen or Kumo. This means that all of open, close, high and low must be under the selected item.

You can configure which of the three items is used for stopping a position, with <code>TENKAN_STOP</code>, <code>KIJUN_STOP</code> or <code>KUMO_STOP</code>. If multiple of these parameters are set to true, the first of which occurs will close the position. Make sure to use different lines for closing and stopping a position.

After a stop is hit, the "alert" conditions for a long or short must happen again before another position is opened.


## Strategy parameters

Following settings options are available for `ichimoku` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `ichimoku`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Margin settings

Margin settings control settings like leverage and the target for ROE.
These parameters are relevant when using `ichimoku` as buy and/or sell method.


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
</tbody>
</table>


### Buy settings

Buy settings are the primary trigger for opening long positions.
These parameters control the execution of buy orders when using `ichimoku` as buy method.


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

Sell settings are the primary trigger for opening short positions.
These parameters control the execution of sell orders when using `ichimoku` as sell method.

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

#### Relevant indicators for buying with `ichimoku`

These settings have a direct effect on buying with `ichimoku`.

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
<td><h5><code>TENKAN_PERIOD</code></h5></td>
<td>9</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating Tenkan-sen.

</td>
</tr>
<tr>
<td><h5><code>KIJUN_PERIOD</code></h5></td>
<td>26</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating Kijun-sen.

</td>
</tr>
<tr>
<td><h5><code>SENKOUSPAN_PERIOD</code></h5></td>
<td>52</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating Senkou span.

</td>
</tr>
<tr>
<td><h5><code>DISPLACEMENT</code></h5></td>
<td>26</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for displacing Kumo and Chikou-span.

</td>
</tr>
<tr>
<td><h5><code>KUMO_CLOSE</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to close a position when the current candle moves completely below (long) or above (short) Kumo.

Do not enable multiple close methods.
</td>
</tr>
<tr>
<td><h5><code>KIJUN_CLOSE</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to close a position when the current candle moves completely below (long) or above (short) Kijun-sen.

Do not enable multiple close methods.
</td>
</tr>
<tr>
<td><h5><code>TENKAN_CLOSE</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to close a position when the current candle moves completely below (long) or above (short) Tenkan-sen.

Do not enable multiple close methods.
</td>
</tr>
<tr>
<td><h5><code>ROE_CLOSE</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to stop a position when <code>ROE</code> is reached.

Do not enable multiple close methods.
</td>
</tr>
<tr>
<td><h5><code>KUMO_STOP</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to stop a position when the current candle moves completely below (long) or above (short) Kumo.

Do not enable multiple stop methods.
</td>
</tr>
<tr>
<td><h5><code>KIJUN_STOP</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to stop a position when the current candle moves completely below (long) or above (short) Kijun-sen.

Do not enable multiple stop methods.
</td>
</tr>
<tr>
<td><h5><code>TENKAN_STOP</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to close a position when the current candle moves completely below (long) or above (short) Tenkan-sen.

Do not enable multiple stop methods.
</td>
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

TrailMe is not intented to be used for margin trading.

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
| `DOUBLE_CHECK_GAIN` | Placeholder. |
| `FAST_SMA` | Placeholder. |
| `GAIN` | Placeholder. |
| `HIGH_BB` | Placeholder. |
| `ICHIMOKU_PROTECTION` | Placeholder. |
| `KIJUN_BUY` | Placeholder. |
| `KIJUN_SELL` | Placeholder. |
| `KUMO_BUY` | Placeholder. |
| `KUMO_SELL` | Placeholder. |
| `KUMO_SENTIMENTS` | Placeholder. |
| `LONG_LEVEL` | Placeholder. |
| `LOW_BB` | Placeholder. |
| `MACD_LONG` | Placeholder. |
| `MACD_SHORT` | Placeholder. |
| `MACD_SIGNAL` | Placeholder. |
| `MEAN_REVERSION` | Placeholder. |
| `PP_BUY` | Placeholder. |
| `PP_SELL` | Placeholder. |
| `SELLLVL1` | Placeholder. |
| `SELLLVL2` | Placeholder. |
| `SELLLVL3` | Placeholder. |
| `SELLLVL` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `SHORT_LEVEL` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `STOP_LIMIT` | Placeholder. |
| `TAKE_BUY` | Placeholder. |
| `TBUY_RANGE` | Placeholder. |
| `TENKAN_BUY` | Placeholder. |
| `TENKAN_SELL` | Placeholder. |
| `TP_PROFIT_ONLY` | Placeholder. |
| `TP_RANGE` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |


