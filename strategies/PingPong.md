## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Pingpong

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

This strategy can be used for pairs that move up and down between a predictable price range for longer periods. You set fixed prices at which Gunbot should buy and sell, Gunbot will buy or sell as soon as the exact target is hit or exceeded.


To refine this strategy, other indicators are available to be used as confirmation for both buying and selling. For example you could have Gunbot buy at a specific price only when RSI is 30 or lower.


This strategy can be also used to trade purely on signals from confirming indicators, by setting unrealistic buy and sell prices.


> **Warning:**
> Gain protection is optional for this strategy. Be aware that this can lead to sell orders below your break-even point.


>[Pingpong tuner (thanks @allanster!)](https://gunthy.org/forum/index.php/topic,1788.0.html)


> **Contents:**
> 1. [Trading example](#trading-example)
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


## Trading example

![pp](https://user-images.githubusercontent.com/2372008/47226031-c4df8f80-d3bf-11e8-9b8d-485d04365ac2.PNG)
*Example of how trading with this strategy can perform. [Details and settings](https://www.tradingview.com/chart/BTCUSD/u0VqADZY-Pingpong-Gunbot-trading-strategy/)*


## Strategy parameters

Following settings options are available for `pp` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `pp`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Buy settings

Buy settings are the primary trigger for buy orders.
These parameters control the execution of buy orders when using `pp` as buy method.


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
<td><h5><code>PP_BUY</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represents a price in base currency.</strong></em>

<br>This sets the exact target price for placing a buy order. A buy order will be placed as soon as this price is hit or an even better price is available.

For example: when trading a BTC-x pair with <code>PP_BUY</code> set to 0.00123456, a buy order will be placed in the first cycle where the price reaches 0.00123456 or lower.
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
</tbody>
</table>



### Sell settings

Sell settings are the primary trigger for sell orders.
These parameters control the execution of sell orders when using `pp` as sell method.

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
<td><h5><code>PP_SELL</code></h5></td>
<td>99999</td>
<td><em><strong>Values: numerical – represents a price in base currency.</strong></em>

<br>This sets the exact target price for placing a sell order. A sell order will be placed as soon as this price is hit or an even better price is available. 

For example: when trading a BTC-x pair with <code>PP_SELL</code> set to 0.00123456, a buy order will be placed in the first cycle where the price reaches 0.00123456 or lower.
</td>
</tr>
<tr>
<td><h5><code>SELL_ENABLED</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to false to prevent Gunbot from placing sell orders. Affects all types of sell orders.</td>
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

#### Relevant indicators for trading with `pp`

As `pp` is purely price based, there are no indicators that directly influence trading with `pp`.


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
| `TAKE_BUY` | Placeholder. |
| `TAKE_PROFIT` | Placeholder. |
| `TBUY_RANGE` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TP_PROFIT_ONLY` | Placeholder. |
| `TP_RANGE` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |