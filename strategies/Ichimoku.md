## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Ichimoku

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

>[Info on Ichimoku cloud](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:ichimoku_cloud)


Using the Ichimoku indicator, you can setup Gunbot to trade when a complete candle crosses Kumo, Tenkan-Sen or Kijun-Sen. You can configure which line should be used for buy and/or sell orders.


> **Warning:**
> Gain protection is optional for this strategy. Be aware that this can lead to sell orders below your break-even point.


> **Contents:**
> 1. [How to work with this strategy](#how-to-work-with-this-strategy)
> 2. [Strategy parameters](#strategy-parameters)
> 3. [Buy settings](#buy-settings)
> 4. [Sell settings](#sell-settings)
> 5. [Balance settings](#balance-settings)
> 6. [Indicator settings](#indicator-settings)
> 7. [Dollar cost avg settings](#dollar-cost-avg-settings)
> 8. [Reversal trading settings](#reversal-trading-settings)
> 9. [TrailMe settings](#trailme-settings)
> 10. [Misc settings](#misc-settings)
> 11. [Placeholders](#placeholders)



## How to work with this strategy

### Buying
A buy order is placed when the current candle goes completely below Kumo, Tenkan-Sen or Kijun-Sen. You can configure which line should be used for buy orders.

### Selling 
A sell order is placed when the current candle goes completely above Kumo, Tenkan-Sen or Kijun-Sen. You can configure which line should be used for sell orders.

Using an additional momentum indicator is recommended.


## Strategy parameters

Following settings options are available for `ichimoku` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `ichimoku`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Buy settings

Buy settings are the primary trigger for buy orders.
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
</tr>
<tr>
<td><h5><code>KUMO_BUY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to buy when the last candle moves completely below Kumo.

Do not enable multiple buy methods.
</td>
</tr>
<tr>
<td><h5><code>KIJUN_BUY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to buy when the last candle moves completely below Kijun-sen.

Do not enable multiple buy methods.
</td>
</tr>
<tr>
<td><h5><code>TENKAN_BUY</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to buy when the last candle moves completely below Tenkan-sen.

Do not enable multiple buy methods.
</td>
</tr>
<tr>
<td><h5><code>KUMO_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to sell when the last candle moves completely above Kumo.

Do not enable multiple sell methods.
</td>
</tr>
<tr>
<td><h5><code>KIJUN_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to sell when the last candle moves completely above Kijun-sen.

Do not enable multiple sell methods.
</td>
</tr>
<tr>
<td><h5><code>TENKAN_SELL</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to sell when the current candle moves completely above Tenkan-sen.

Do not enable multiple sell methods.
</td>
</tr>
<tr>
<td><h5><code>KUMO_SENTIMENTS</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to only allow trades when they are confirmed by the cloud. Set this to false to ignore Kumu trends. 

<br>When enabled, buy orders can only happen above Kumo, sell orders can only happen below Kumo.
</td>
</tr>
<tr>
<td><h5><code>ICHIMOKU_PROTECTION</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to false and Gunbot will not close position if the current candle touches kumo on opposite direction of your position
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

Orders resulting from trailing are only placed when the main strategy criteria are met, and confirming indicators (if any) allow the order. All these conditions must occur in the same cycle. The strategy requirements for this strategy are that the last candle is completely above/below the set ichimoku line, this leaves room for additional trailing.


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
| `FAST_SMA` | Placeholder. |
| `HIGH_BB` | Placeholder. |
| `KIJUN_CLOSE` | Placeholder. |
| `KIJUN_STOP` | Placeholder. |
| `KUMO_CLOSE` | Placeholder. |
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
| `SHORT_LEVEL` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |





