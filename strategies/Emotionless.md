## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Emotionless

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**



The Emotionless strategy is fully tuned and ready to use, even for novice traders! It's meant to be a relatively safe strategy, with modest but steady gains.

With this strategy, you don't need to think about setting the right or best parameters: it's all there already. You only need to set the basics like your trading limit and choose on which pairs you want to trade. Optionally, you can increase `GAIN` slightly.

The specifics for how this trading strategy exactly works will not be disclosed.

**Some extra features are available for users of Gunbot Standard edition and higher. These are marked below.**


![emotionless-trades](https://user-images.githubusercontent.com/2372008/44547052-27971080-a71a-11e8-8919-c47ecbfc54ef.png)

*Chart showing actual trades by Emotionless. Each sell order gained ~0.6%*


> **Contents:**
> 1. [Strategy parameters](#strategy-parameters)
> 2. [Buy settings](#buy-settings)
> 3. [Sell settings](#sell-settings)
> 4. [Balance settings](#balance-settings)
> 5. [Indicator settings](#indicator-settings)
> 6. [Dollar cost avg settings](#dollar-cost-avg-settings)
> 7. [Reversal trading settings](#reversal-trading-settings)
> 8. [TrailMe settings](#trailme-settings)
> 9. [Misc settings](#misc-settings)
> 10. [Placeholders](#placeholders)



## Strategy parameters

Following settings options are available for `emotionless` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `emotionless`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Buy settings

Buy settings are the primary trigger for buy orders.
These parameters control the execution of buy orders when using `emotionless` as buy method.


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
<td><h5><code>BUY_LEVEL</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the target for buying at a percentage below the lowest EMA.

When you set this to 1, the target for buy orders is 1% below the currently lowest EMA. Due to trailing, it is possible Gunbot will buy slightly higher than the target.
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
These parameters control the execution of sell orders when using `emotionless` as sell method.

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
<td><h5><code>GAIN</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>This sets the target for selling. Gunbot will attempt to sell when prices reaches the set percentage above the break-even point.

If you want to have 2% profit per trade, set this to 2. Due to trailing, it is possible Gunbot will sell slightly under the target.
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

<br>This is an extra check that looks at your recent trading history to verify <code>GAIN</code> will be reached before placing a sell order.
</td>
</tr>
</tbody>
</table>




### Balance settings

[[Go to balance settings|balance settings]] 


### Indicator settings

#### Relevant indicators for buying with `emotionless`

These settings have a direct effect on buying with `emotionless`, because `BUY_LEVEL` is dependant on EMA.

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
</tbody>
</table>



#### Confirming indicators + advanced indicator settings

**This is not available for Gunbot Starter.**

[[Go to confirming indicators|confirming indicators]] 



### Dollar cost avg settings

**This is not available for Gunbot Starter.**

[[Go to Dollar cost avg (DCA)|Double up]]


### Reversal trading settings

**This is not available for Gunbot Starter.**
These settings can be used, but they are not tested and not intended for use with `emotionless`. Use at your own risk.

[[Go to reversal trading|Reversal-trading]]



### TrailMe settings

**This is not available for Gunbot Starter.**

These settings can be used, but they are not tested and not intended for use with `emotionless`. Use at your own risk.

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