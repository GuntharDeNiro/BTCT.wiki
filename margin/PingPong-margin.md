## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Pingpong (margin)

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

This page describes how margin trading on Bitmex works with the [[PingPong|PingPong]] strategy. The triggers for trades are slightly different than in the same strategy for regular trading. 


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

The examples below show how the basic triggers for <code>pp</code> work. Additionally, you can use confirming indicators and settings like ROE trailing.

### Long (regular: trend following)

![image](https://user-images.githubusercontent.com/2372008/53484739-c5321a80-3a84-11e9-8533-19b39b9f5e89.png)

- A long position is opened when the ask price is equal to or above <code>PP_BUY</code>.
- Position is closed when the desired <code>ROE</code> (return on equity) is reached. This is a percentage from the entry point, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>ROE</code>: 1. 
- A position is closed at loss when <code>STOP_LIMIT</code> is reached. This is a percentage from the entry point in the opposite direction of your profit target, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>STOP_LIMIT</code>: 1. 

### Short (regular: trend following)

![image](https://user-images.githubusercontent.com/2372008/53487073-cfefae00-3a8a-11e9-92c8-329ef27e0aa5.png)

- A short position is opened when the bid price is equal to or below <code>PP_SELL</code>.
- Position is closed when the desired <code>ROE</code> (return on equity) is reached. This is a percentage from the entry point, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>ROE</code>: 1. 
- A position is closed at loss when <code>STOP_LIMIT</code> is reached. This is a percentage from the entry point in the opposite direction of your profit target, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>STOP_LIMIT</code>: 1. 

### Long (mean reversion mode)

In <code>MEAN_REVERSION</code> mode the behavior for <code>PP_BUY</code> and <code>PP_SELL</code> is reversed in this strategy.

![image](https://user-images.githubusercontent.com/2372008/53483654-3f14d480-3a82-11e9-986f-98d2cb74bd2f.png)

- A long position is opened when the ask price is equal to or below <code>PP_BUY</code>.
- Position is closed when the desired <code>ROE</code> (return on equity) is reached. This is a percentage from the entry point, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>ROE</code>: 1. 
- A position is closed at loss when <code>STOP_LIMIT</code> is reached. This is a percentage from the entry point in the opposite direction of your profit target, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>STOP_LIMIT</code>: 1. 



### Short (mean reversion mode)

In <code>MEAN_REVERSION</code> mode the behavior for <code>PP_BUY</code> and <code>PP_SELL</code> is reversed in this strategy.

![image](https://user-images.githubusercontent.com/2372008/53487369-b8fd8b80-3a8b-11e9-996a-26ba327902f1.png)

- A short position is opened when the bid price is equal to or above <code>PP_SELL</code>.
- Position is closed when the desired <code>ROE</code> (return on equity) is reached. This is a percentage from the entry point, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>ROE</code>: 1. 
- A position is closed at loss when <code>STOP_LIMIT</code> is reached. This is a percentage from the entry point in the opposite direction of your profit target, not taking leverage into consideration. Regardless what leverage is used, 1% price difference from your entry equals <code>STOP_LIMIT</code>: 1. 


## Strategy parameters

Following settings options are available for `pp` and can be set in the strategy configurator of the GUI or the strategies section of the config.js file.


These settings are global and apply to all pairs running this strategy. When you want a specific parameter to be different for one or more pairs, use an [[override|Gunbot-settings#overrides]] at the pair level.


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `pp`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]].


### Margin settings

Margin settings control settings like leverage and the target for ROE.
These parameters are relevant when using `pp` as buy and/or sell method.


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
<tr>
<td><h5><code>MEAN_REVERSION</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, the strategy follows a mean reversion way of trading, instead of trend following. 

A long position is opened when the ask price is equal to or lower than <code>PP_BUY</code>.

A short position is opened when the bid price is equal to or higher than <code>PP_SELL</code>.</td>
</tr>
</tbody>
</table>


### Buy settings

Buy settings are the primary trigger for opening long positions.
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

Sell settings are the primary trigger for opening short positions.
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
| `BUY_LEVEL` | Placeholder. |
| `BUY_RANGE` | Placeholder. |
| `DISPLACEMENT` | Placeholder. |
| `DOUBLE_CHECK_GAIN` | Placeholder. |
| `FAST_SMA` | Placeholder. |
| `GAIN` | Placeholder. |
| `HIGH_BB` | Placeholder. |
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
| `LONG_LEVEL` | Placeholder. |
| `LOW_BB` | Placeholder. |
| `MACD_LONG` | Placeholder. |
| `MACD_SHORT` | Placeholder. |
| `MACD_SIGNAL` | Placeholder. |
| `RENKO_ATR` | Placeholder. |
| `RENKO_BRICK_SIZE` | Placeholder. |
| `RENKO_PERIOD` | Placeholder. |
| `SELLLVL1` | Placeholder. |
| `SELLLVL2` | Placeholder. |
| `SELLLVL3` | Placeholder. |
| `SELLLVL` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `SENKOUSPAN_PERIOD` | Placeholder. |
| `SHORT_LEVEL` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `TAKE_BUY` | Placeholder. |
| `TAKE_BUY` | Placeholder. |
| `TAKE_PROFIT` | Placeholder. |
| `TBUY_RANGE` | Placeholder. |
| `TBUY_RANGE` | Placeholder. |
| `TENKAN_BUY` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `TENKAN_SELL` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TP_PROFIT_ONLY` | Placeholder. |
| `TP_PROFIT_ONLY` | Placeholder. |
| `TP_RANGE` | Placeholder. |
| `TP_RANGE` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |
