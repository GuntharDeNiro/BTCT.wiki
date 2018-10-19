# Stepgain

> [Info on EMA](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average)

Stepgain follows the markets trend, and buys or sells as soon as the trend reverses. Assuming a trend reversal (from downtrend to uptrend) usually takes place close to the bottom of a price movement, this allows you to buy shortly after a price bottomed. Similarly, selling takes place when an uptrend turns into a downtrend. 


Buying with Stepgain is based on [EMA](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average), enabling Gunbot to start looking for a trend reversal after a set percentage below the lowest EMA is reached.


Trends are calculated automatically by XTrend and are visible in your logs. XTrend results can vary depending on your setting for `PERIOD`. 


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


Using the `BUY_METHOD` and `SELL_METHOD` parameters you can combine different methods for buying and selling. This strategy page assumes both `BUY_METHOD` and `SELL_METHOD` are set to `stepgain`. Accepted values are all strategy names as listed [[here|About-Gunbot-strategies]] (case sensitive).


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

These settings have no function for buying with `stepgain` and act as placeholders. Do not remove them.

| Parameter | Description |
| --------- | ------------ |
| `PP_BUY` | Placeholder. |
| `BUY_LEVEL` | Placeholder. |
| `BUY_RANGE` | Placeholder. |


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

This option should not be used together with reversal trading.</td>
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
</tbody>
</table>

These settings have no function for selling with `stepgain` and act as placeholders. Do not remove them.

| Parameter | Description |
| --------- | ------------ |
| `PP_SELL` | Placeholder. |
| `GAIN` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |


### Balance settings

Configure balance related settings for your strategy. 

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
<td><h5><code>TRADING_LIMIT</code></h5></td>
<td>0.002</td>
<td><em><strong>Values: numerical – represents an amount in base currency.</strong></em>

<br>This value defines the trading limit for each buy order. Make sure to always set this higher than <code>MIN_VOLUME_TO_BUY</code> & <code>MIN_VOLUME_TO_SELL</code>.

When you set this to 0.1 and trade BTC-x pairs, Gunbot will place a buy order worth 0.1 BTC each time it buys.
When trading a fiat pair like USDT-x, set a whole number like 100 as <code>TRADING_LIMIT</code>.
</td>
</tr>
<tr>
<td><h5><code>TL_PERC</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represent a percentage of available base currency.</strong></em>

<br>Alternative method for setting the investment per buy order as a percentage of the available base currency at the time the trade takes place.

Any value above 0 makes Gunbot ignore <code>TRADING_LIMIT</code> and uses the set percentage instead.
For example: when set to 10, trading BTC-ALT and you have 1 BTC available at the time Gunbot places a buy order, an order of 0.1 BTC is placed.
</td>
</tr>
<tr>
<td><h5><code>TL_ALLIN</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Alternative method for setting the investment per buy order to use all available base currency at the time the trade takes place.
</td>
</tr>
<tr>
<td><h5><code>TRADING_FEES</code></h5></td>
<td>0.25</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>This sets the trading fees paid to the exchange. Gunbot uses this data to calculate the break-even point.

Does your exchange charge 0.25% fees per trade? Then set this to 0.25. When your exchange has different fees for different types of trades, set the average fees per trade.

Trading fees are reflected in the average bought price. Exchanges only calculate fees after the trade comes in, Gunbot needs to know about fees before the trade is sent to the exchange.
</td>
</tr>
<tr>
<td><h5><code>FUNDS_RESERVE</code></h5></td>
<td>0.0001</td>
<td><em><strong>Values: numerical – represents an amount in base currency.</strong></em>

<br>Sets an amount of base currency that will not be traded. For a BTC-x pair, funds in BTC would be reserved according to this setting. For ETH- pairs ETH would be reserved, etc. It is recommended to use the same value for all pairs of the same base currency you run.

For example: when <code>FUNDS_RESERVE</code> is set to 0.5 for trading BTC-x pairs then 0.5 BTC will not be used by Gunbot.</td>
</tr>
<tr>
<td><h5><code>KEEP_QUOTE</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represents an amount in quote currency.</strong></em>

<br>Sets an amount of quote currency that will not be sold. For a BTC-ALT pair, a set amount of ALT will not be sold.

For example: when <code>KEEP_QUOTE</code> is set to 10 for trading BTC-BNB, then Gunbot will leave 10 BNB in your account when placing a sell order, any balance above 10 will get sold as long as it is worth more than <code>MIN_VOLUME_TO_SELL</code>.

To make sure trading continues after a sell order where an amount of quote is kept, make sure to set <code>MIN_VOLUME_TO_SELL</code> at least higher than the assumed value of the kept quote (expressed in base currency). When you do not do this, and set <code>MIN_VOLUME_TO_SELL</code> lower than the value of quote kept, Gunbot will attempt to sell again after the initial sell order (as balance is higher than <code>MIN_VOLUME_TO_SELL</code>) - which won't succeed since you only own the  amount specified in <code>KEEP_QUOTE</code>.</td>
</tr>
</tbody>
</table>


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
</tbody>
</table>



#### Confirming indicators + advanced indicator settings

Settings to configure additional indicators as confirmation for buying or selling. These do not apply to reversal trading, for double up orders only the selected indicator for <code>DU_METHOD</code> applies.

Orders are placed when both the main strategy settings and confirming indicators meet the market situation. When TrailMe is used too, it must finish trailing while other conditions meet. All these conditions must occur in the same cycle.

Especially when TrailMe is used together with confirming indicators, it makes sense to not set the indicators too strict as all order criteria must happen in the same cycle for an order to be placed (strategy conditions + indicator conditions + hitting trailing stop).

Indicators in Gunbot are calculated with live data. For example for a 14 period RSI calculation, that means that the period close values for the past 13 completed candles are used, plus the live data for the current cycle.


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
<td><h5><code>RSI_BUY_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only buys when both strategy buying conditions and <code>RSI_BUY_LEVEL</code> are met.</td>
</tr>
<tr>
<td><h5><code>RSI_SELL_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only sells when both strategy selling conditions and <code>RSI_SELL_LEVEL</code> are met.</td>
</tr>
<tr>
<td><h5><code>RSI_METHOD</code></h5></td>
<td>oscillator</td>
<td><em><strong>Values: oscillator or cross.</strong></em>

<br>Sets the method for using RSI. See <code>RSI_BUY_LEVEL</code> and <code>RSI_SELL_LEVEL</code> for detailed describtions of both methods.</td>
</tr>
<tr>
<td><h5><code>RSI_BUY_LEVEL</code></h5></td>
<td>30</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Set this to the [RSI](https://www.investopedia.com/terms/r/rsi.asp) level you want to allow buy orders at.

<code>RSI_METHOD</code> = oscillator: when set to 40, buy orders will only be placed when RSI is 40 or lower.

<code>RSI_METHOD</code> = cross: when set to 40, buy orders will only be placed when RSI crosses over 40.</td>
</tr>
<tr>
<td><h5><code>RSI_SELL_LEVEL</code></h5></td>
<td>70</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Set this to the [RSI](https://www.investopedia.com/terms/r/rsi.asp) level you want to allow sell orders at.

<code>RSI_METHOD</code> = oscillator: when set to 60, sell orders will only be placed when RSI is 60 or higher.

<code>RSI_METHOD</code> = cross: when set to 60, sell orders will only be placed when RSI crosses under 60.</td>
</tr>
<tr>
<td><h5><code>RSI_LENGTH</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating RSI.
</td>
</tr>
<tr>
<td><h5><code>STOCH_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only trades when both strategy trade conditions and <code>STOCH_BUY_LEVEL</code>/<code>STOCH_SELL_LEVEL</code> are met.</td>
</tr>
<tr>
<td><h5><code>STOCH_METHOD</code></h5></td>
<td>oscillator</td>
<td><em><strong>Values: oscillator or cross.</strong></em>

<br>Sets the method for using Stochastic. See <code>STOCH_BUY_LEVEL</code> and <code>STOCH_SELL_LEVEL</code> for detailed describtions of both methods.</td>
</tr>
<tr>
<td><h5><code>STOCH_BUY_LEVEL</code></h5></td>
<td>20</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Set this to the maximum [Stochastic](https://www.investopedia.com/terms/s/stochasticoscillator.asp) level you want to allow buy orders at. 

When set to 30, buy orders will only be placed when Stochastic is between 0 and 30.

<code>STOCH_METHOD</code> = oscillator: a buy signal occurs when both Stoch %K and %D are below the set buy level.

<code>STOCH_METHOD</code> = cross: a buy signal occurs when both Stoch %K and %D are below the set buy level, additionally %K must cross over %D.
</td>
</tr>
<tr>
<td><h5><code>STOCH_SELL_LEVEL</code></h5></td>
<td>80</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Set this to the minimum [Stochastic](https://www.investopedia.com/terms/s/stochasticoscillator.asp) level you want to allow sell orders at. 

When set to 70, sell orders will only be placed when Stochastic is between 70 and 100.

<code>STOCH_METHOD</code> = oscillator: a sell signal occurs when both Stoch %K and %D are above the set sell level.

<code>STOCH_METHOD</code> = cross: a sell signal occurs when both Stoch %K and %D are above the set sell level, additionally %K must cross down %D.
</td>
</tr>
<tr>
<td><h5><code>STOCH_K</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, represents a number of periods.</strong></em>

<br>The number of periods used for calculating Stochastic %K.</td>
</tr>
<tr>
<td><h5><code>SLOW_STOCH_K</code></h5></td>
<td>3</td>
<td><em><strong>Values: numerical, represents a number of periods.</strong></em>

<br>The number of periods used for calculating Slow Stochastic %K.</td>
</tr>
<tr>
<td><h5><code>STOCH_D</code></h5></td>
<td>3</td>
<td><em><strong>Values: numerical, represents a number of periods.</strong></em>

<br>The number of periods used for calculating Stochastic %D.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only trades when both strategy trade conditions and <code>STOCHRSI_BUY_LEVEL</code>/<code>STOCHRSI_SELL_LEVEL</code> are met.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_METHOD</code></h5></td>
<td>oscillator</td>
<td><em><strong>Values: oscillator or cross.</strong></em>

<br>Sets the method for using StochRSI. See <code>STOCHRSI_BUY_LEVEL</code> and <code>STOCHRSI_SELL_LEVEL</code> for detailed describtions of both methods.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_BUY_LEVEL</code></h5></td>
<td>0.2</td>
<td><em><strong>Values: numerical, ranging between 0 and 1.</strong></em>

<br>Set this to the [StochRSI](https://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:stochrsi) level you want to allow buy orders at.

<code>STOCHRSI_METHOD</code> = oscillator: when set to 0.2, buy orders will only be placed when StochRSI is 0.2 or lower.

<code>STOCHRSI_METHOD</code> = cross: when set to 0.2, buy orders will only be placed when StochRSI crosses over 0.2.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_SELL_LEVEL</code></h5></td>
<td>0.8</td>
<td><em><strong>Values: numerical, ranging between 0 and 1.</strong></em>

<br>Set this to the [StochRSI](https://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:stochrsi) level you want to allow sell orders at.

<code>RSI_METHOD</code> = oscillator: when set to 0.8, sell orders will only be placed when StochRSI is 0.8 or higher.

<code>RSI_METHOD</code> = cross: when set to 0.8, sell orders will only be placed when StochRSI crosses under 0.8.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_LENGTH</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating StochRSI.
</td>
</tr>
<tr>
<td><h5><code>MFI_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only sells when both strategy selling conditions and <code>MFI_BUY_LEVEL</code>/<code>MFI_SELL_LEVEL</code> are met.</td>
</tr>
<tr>
<td><h5><code>MFI_BUY_LEVEL</code></h5></td>
<td>30</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Defines the maximum [MFI](https://www.investopedia.com/terms/m/mfi.asp) level you want to allow buy orders at.

When set to 30, buy orders will only be placed when MFI is between 0 and 30.</td>
</tr>
<tr>
<td><h5><code>MFI_SELL_LEVEL</code></h5></td>
<td>70</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Set this to the minimum [MFI](https://www.investopedia.com/terms/m/mfi.asp) level you want to allow sell orders at.

For example: when set to 70, sell orders will only be placed when MFI is between 70 and 100.</td>
</tr>
<tr>
<td><h5><code>MFI_LENGTH</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating MFI.

MFI is calculated using an array of the period close prices of <code>MFI_LENGTH</code>-1 candles and the last price.
</td>
</tr>
<tr>
<td><h5><code>ADX_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will enable [ADX](https://www.investopedia.com/terms/a/adx.asp) as a confirming indicator, only allowing trades when the trend strong enough to meet or exceeds the set <code>ADX_LEVEL</code>. 

ADX measures both up- and downtrends, when DI + is lower than DI - prices are moving up (these values are visible in the logs). When DI - is lower than DI +, prices are moving down. The ADX value indicates the strength of the current up- or downtrend.</td>
</tr>
<tr>
<td><h5><code>ADX_LEVEL</code></h5></td>
<td>25</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Sets the minimum trend level that needs to be reached for orders to be allowed. This affects both buy and sell orders.

When set to 25, trades will only be placed when ADX is between 25 and 100.</td>
</tr>
<tr>
<td><h5><code>DI_PERIOD</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Sets the number of candles used to calculate ADX.</td>
</tr>
<tr>
<td><h5><code>EMASPREAD</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will enable EMASPREAD as a confirming indicator for both buy and sell orders. The spread is calculated each cycle by subtracting the lowest EMA value from the highest EMA. 

A buy signal occurs when EMA1 (slow EMA) is at least <code>EMAx</code> higher than EMA2 (fast EMA) and the EMASPREAD value starts to decrease (after having increased first). A sell signal occurs when EMA1 (slow EMA) is at least <code>EMAx</code> lower than EMA2 (fast EMA) and the EMASPREAD value starts to increase (after having decreased first).</td>
</tr>
<tr>
<td><h5><code>EMAx</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical, represents a percentage.</strong></em>

<br>Sets the minimum percentage difference between EMA1 and EMA2 for <code>EMASPREAD</code>.

When set to 1, the spread must reach at least 1% before <code>EMASPREAD</code> can trigger a buy or sell.</td>
</tr>
<tr>
<td><h5><code>EMA_LENGTH</code></h5></td>
<td>50</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want be available for calculating EMA1 and EMA2.
</td>
</tr>
<tr>
<td><h5><code>BTC_PND_PROTECTION</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

Setting this to true disables buy orders when there is too much price and volume pressure on BTC. This setting is dependent on <code>BTC_MONEY_FLOW</code>. Only use this if BTC pumps have a significant effect on your trading pair.</td>
</tr>
<tr>
<td><h5><code>BTC_MONEY_FLOW</code></h5></td>
<td>35</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Sets the value on the Money Flow Index (MFI) for BTC-USD that <code>BTC_PND_PROTECTION</code> disables orders for. As soon as MFI hits the set value or drops below it, <code>BTC_PND_PROTECTION</code> will be active.

The default value of 35 indicates that the BTC-USD market is moving into oversold territory and might start pumping soon, no buy orders would be placed while BTC-USD MFI is between 35 and 0. As long as BTC-USD is the defined oversold territory, no orders will be placed.</tr>
</tr>
<tr>
<td><h5><code>BTC_PND_PERIOD</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating MFI for <code>BTC_PND_PROTECTION</code>.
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
<td><em><strong>Values: numerical (recommended: between 1.9 and 2.1) - represents a multiplier value used in the Bollinger Bands calculation.</strong></em>

<br>This value defines the multiplier used for calculating the lower and upper Bollinger Bands.</td>
</tr>
<tr>
<td><h5><code>CANDLES_LENGTH</code></h5></td>
<td>99</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want Gunbot to pull from the exchange, which are available for calculating other indicators. Always make sure that this setting is high enough for other indicators to be properly calculated. Please be aware that exchanges won't always provide the number of specified candles, often it is less.
</td>
</tr>
</tbody>
</table>


These indicator settings have no function for `stepgain` and act as placeholders. Do not remove them.

| Parameter | Description |
| --------- | ------------ |
| `HIGH_BB` | Placeholder. |
| `LOW_BB` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `FAST_SMA` | Placeholder. |
| `MACD_SHORT` | Placeholder. |
| `MACD_LONG` | Placeholder. |
| `MACD_SIGNAL` | Placeholder. |
| `ATRX` | Placeholder. |
| `ATR_PERIOD` | Placeholder. |
| `KUMO_SENTIMENTS` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `KIJUN_PERIOD` | Placeholder. |
| `SENKOUSPAN_PERIOD` | Placeholder. |



### Dollar cost avg settings

Settings for using [[Double Up|Double up]].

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
<td><h5><code>DOUBLE_UP</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, <code>DOUBLE_UP</code> will try to get rid of bags by averaging down. Works on all strategies. Averaging down can use up a lot of balance, make sure you have enough of your base currency available to cover each double up buy. Gunbot will start averaging down a bag according to your setting for <code>DU_METHOD</code>.

Averaging down means that you buy more units at a lower price, bringing down the average price per unit.</td>
</tr>
<tr>
<td><h5><code>DU_METHOD</code></h5></td>
<td>HIGHBB</td>
<td><em><strong>Values: HIGHBB or RSI</em>. 

<br>This sets the trigger for placing buy orders with double up. 
When set to <strong>HIGHBB</strong> Gunbot will start averaging down a bag when the actual upper Bollinger Band drops below bought price (not the distance from it as set in <code>HIGH_BB</code>) and the current price is a percentage below last bought price, as set in <code>DU_BUYDOWN</code>.

<br>When set to <strong>RSI</strong>, buy orders will only be placed when the set <code>RSI_BUY_LEVEL</code> is reached and the current price is a percentage below last bought price, as set in <code>DU_BUYDOWN</code>.</td>
</tr>
<tr>
<td><h5><code>DOUBLE_UP_CAP</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical - represents a ratio.</strong></em>

<br>This defines the ratio to the pairs balance to be used for each consecutive buy when doubling up. Setting it to 0.5 would mean it uses a 0.5:1 ratio for averaging down. It is recommended to set this as high as you can afford, to increase your chance to actually average down and sell at profit. Make sure that the resulting amount for the first double up order exceeds <code>MIN_VOLUME_TO_SELL</code>

Example with ratio of 1: initial buy of 100 LTC, first double up buy order is 100 LTC, second will be 200 LTC, then 400 LTC, etc. Example with 0.5 ratio: initial buy of 100 LTC, first double up buy order is 50 LTC, then 75 LTC, then 112.5 LTC.</td>
</tr>
<tr>
<td><h5><code>DU_CAP_COUNT</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical - represents a number.</strong></em>

<br>Sets the maximum number of times double up orders may be placed.

When set to 1, a maximum number of 1 double up orders will be placed to average down. When you set this higher, double up can place more orders and has a higher chance of effectively averaging down and come closer to a profitable exit point each time it places a double up order.</td>
</tr>
<tr>
<td><h5><code>DU_BUYDOWN</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical, ranging between 1 and 99 - represents a percentage.</strong></em>

<br>The minimum price drop compared to the last bought price that needs to occur for double up buys to be placed.</td>
</tr>
<tr>
<td><h5><code>RSI_DU_BUY</code></h5></td>
<td>30</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Use this to specify the maximum RSI level for buying when <code>DU_METHOD</code> is set to RSI.</td>
</tr>
</tbody>
</table>


### Reversal trading settings

Relevant settings for [[reversal trading|Reversal-trading]] when using `stepgain` as buy or sell method.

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
<td><h5><code>RT_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true and prices drop, reversal trading will try to use the assets originally invested in your bag to accumulate more units, which can be sold for profit earlier than the original bag. When double up is enabled, RT will start when <code>DU_CAP_COUNT</code> is reached.</td>
</tr>
<tr>
<td><h5><code>RT_BUYLVL</code></h5></td>
<td>1</td>
<td><em><strong>Values: 1 / 2 / 3 – represents steps.</strong></em>

<br>This sets which step should be considered for RT_BUY orders:

1: Buy when price drops below <code>RT_BUYLVL1</code> and the trend reverses or price hits <code>RT_BUYLVL2</code>. 
2: Buy when price drops below <code>RT_BUYLVL2</code> and the trend reverses or price hits <code>RT_BUYLVL3</code>. 
3: Buy when price drops below <code>RT_BUYLVL3</code> and the trend reverses.
</td>
</tr>
<tr>
<td><h5><code>RT_BUYLVL1</code></h5></td>
<td>0.6</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the first level below the last bought price to be considered for buying. Only used when <code>RT_BUYLVL</code> is set to 1.

When set to 1, this means that the price needs to be at least 1 percent below the last bought price.
</td>
</tr>
<tr>
<td><h5><code>RT_BUYLVL2</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the second level below the last bought price to be considered for buying. Used when <code>RT_BUYLVL</code> is set to 1 or 2.

When set to 2, this means that the price needs to be at least 2 percent below the last bought price.
</td>
</tr>
<tr>
<td><h5><code>RT_BUYLVL3</code></h5></td>
<td>70</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the third level below the last bought price to be considered for buying. Used when <code>RT_BUYLVL</code> is set to 2 or 3.

When set to 10, this means that the price needs to be at least 10 percent below the last bought price.
</td>
</tr>
<tr>
<td><h5><code>RT_SELLLVL</code></h5></td>
<td>1</td>
<td><em><strong>Values: 1 / 2 / 3 – represents steps.</strong></em>

<br>This sets which step should be considered for RT_SELL orders:

1: Sell when price drops below <code>RT_SELLLVL1</code> and the trend reverses or price hits <code>RT_SELLLVL2</code>. 
2: Sell when price drops below <code>RT_SELLLVL2</code> and the trend reverses or price hits <code>RT_SELLLVL3</code>. 
3: Sell when price drops below <code>RT_SELLLVL3</code> and the trend reverses.
</td>
</tr>
<tr>
<td><h5><code>RT_SELLLVL1</code></h5></td>
<td>0.6</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the first level below the last sell price to be considered for selling. Only used when <code>RT_SELLLVL</code> is set to 1.

When set to 1, this means that the price needs to be at least 1 percent below the last sell price.
</td>
</tr>
<tr>
<td><h5><code>RT_SELLLVL2</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the second level below the last sell price to be considered for selling. Used when <code>RT_SELLLVL</code> is set to 1 or 2.

When set to 2, this means that the price needs to be at least 2 percent below the last sell price.
</td>
</tr>
<tr>
<td><h5><code>RT_SELLLVL3</code></h5></td>
<td>70</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Defines the third level below the last sell price to be considered for selling. Used when <code>RT_SELLLVL</code> is set to 2 or 3.

When set to 10, this means that the price needs to be at least 10 percent below the last sell price.
</td>
</tr>
<tr>
<td><h5><code>RT_GAIN</code></h5></td>
<td>1.5</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>Defines the percentage drop after a buyback to trigger an RT_SELL. Make sure to set this higher then the spread between bid and ask to prevent unwanted buybacks.

When set to 2 and the last buy had a price of 100, an RT_SELL occurs when price is 98 or lower.
</td>
</tr>
<tr>
<td><h5><code>RT_SELL_UP</code></h5></td>
<td>0.3</td>
<td><em><strong>Values: numerical - represents a percentage above the last buy price.</strong></em>

<br>This sets the starting point for trailing up an RT_SELL. Only works when <code>TM_RT_SELL</code> is enabled.

When you set this to 1 and price increases 1% after an RT_BUY, sell trailing gets activated to place the next RT_SELL as high as possible. The sell range is configurable with <code>TRAIL_ME_RT_SELL_RANGE</code>.

Optionally, you can use <code>RT_TREND_ENABLED</code> to only proceed with RT_SELL_UP when forecast trend indicates a strong uptrend.
</td>
</tr>
<tr>
<td><h5><code>RT_TREND_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enables the use of trend forecast for placing RT_BUY or RT_SELL orders when using <code>TM_RT_SELL</code> and/or <code>TRAIL_ME_BUY</code>.

The forecast trend indicator combines smacross, xtrend and the time series forecast to provide an indication of the strength of a trend. This can be used to only place RT_BUY or RT_SELL orders when there is respectively a strong down- or uptrend.
</td>
</tr>
<tr>
<td><h5><code>RT_ONCE</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false</strong></em>

<br>Set this to true to only allow one full RT cycle (until final profit sell), after that the pair is set to not cycle again.

At the end of the RT cycle, the pair <code>enabled</code> setting will be set to false.</td>
</tr>
<tr>
<td><h5><code>RT_ONCE_AND_CONTINUE</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false</strong></em>

<br>Set this to true to only allow one full RT cycle (until final profit sell), after that RT will be disabled to continue normal trading.

At the end of the RT cycle, the <code>RT_ENABLED</code> setting will be set to false for the pair.</td>
</tr>
<tr>

<td><h5><code>RT_MAXBAG_PROTECTION</code></h5></td>
<td>10</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>Sets the maximum difference between the average bought price and current price for starting RT. When the difference is bigger, RT orders won't be placed. This is used as a protection against starting reversal trading on bags that already dropped too much for the process to work effectively.</td>
</tr>
</tbody>
</table>


These reversal trading settings have no function for `stepgain` and act as placeholders. Do not remove them.

| Parameter | Description |
| --------- | ------------ |
| `RT_GAIN` | Placeholder. |
| `RT_BUY_LEVEL` | Placeholder. |



### TrailMe settings

Parameters to configure additional trailing for various types of orders.
Trailing works just like it does for the [[TSSL strategy|TSSL]], the difference being the starting point of trailing. 

Orders resulting from trailing are only placed when the main strategy criteria are met, and confirming indicators (if any) allow the order. All these conditions must occur in the same cycle.

*Because <code>stepgain</code> trades when trends reverse, it is not recommended to use additional trailing for normal buy or sell orders.*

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
<td><h5><code>TRAIL_ME_BUY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing after the normal strategy buy criteria are met.</td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing after the normal strategy sell criteria are met.</td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_DU</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing for double up orders.</td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_RT</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing for RT_BUY orders.</td>
</tr>
<tr>
<td><h5><code>TM_RT_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing for RT_SELL orders above the last RT_BUY rate.</td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_BUY_RANGE</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the buy range for TrailMe. Setting a range of 0.5% at a starting price of 0.1 would set a range between 0.0995 and 0.1005. As long as prices keep moving downwards, the range moves down along with the price. As soon as prices start going upward, the range freezes and a buy order is placed when the price crosses the upper boundary of the range. </td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_SELL_RANGE</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the sell range for TrailMe. Setting a range of 0.5% at a current price of 0.1 would set a range between 0.0995 and 0.1005. As long as prices keep moving upwards, the range moves up along with the price. As soon as prices start going downward, the range freezes and a sell order is placed when the prices crosses the lower boundary of the range.</td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_RT_SELL_RANGE</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the sell range for TrailMe. Setting a range of 0.5% at a current price of 0.1 would set a range between 0.0995 and 0.1005. As long as prices keep moving upwards, the range moves up along with the price. As soon as prices start going downward, the range freezes and a sell order is placed when the prices crosses the lower boundary of the range.</td>
</tr>
</tbody>
</table>


### Misc settings


Miscellaneous settings. 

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
<td><h5><code>STOP_LIMIT</code></h5></td>
<td>60</td>
<td><em><strong>Values: numerical – represents a percentage.</strong></em>

<br>Sets a stop limit to sell a coin at a calculated loss. After a stop limit sell order has been placed, the bot will go into buying mode after <code>TRADES_TIMEOUT</code> has passed and will buy again when market conditions meet your buying strategy.

Setting a stop limit at 60 would make sure that all holdings for a coin are sold when 60% value is lost, compared to the averaged bought price. E.g. average bought price is 100, stop limit is executed at 40 and all assets are sold.</td>
</tr>
<tr>
<td><h5><code>PANIC_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, all coins will be sold at market value as soon as possible. This may incur losses!

You should only enable this when you want to sell your current holdings immediately.</td>
</tr>
<tr>
<td><h5><code>TRADES_TIMEOUT</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represent time in seconds.</strong></em>

<br>This sets a timeout preventing any trades being placed for a pair after the last order. <code>TRADES_TIMEOUT</code> is also in effect after starting the bot. This setting affects both buy and sell orders. While the timeout is active trades will not be placed and you will see <code>Waiting to Trade - Safety Switch is on</code> in the logs.

It is generally safe to maintain a timeout of 0 seconds, however you could increase the timeout when you want to force more time in between orders. </td>
</tr>
<tr>
<td><h5><code>MIN_VOLUME_TO_BUY</code></h5></td>
<td>0.001</td>
<td><em><strong>Values: numerical – represents the total value of a coins holdings in base currency.</strong></em>

<br>Sets a threshold for buy orders. Prevents orders from being placed when <code>TRADING_LIMIT</code> is lower than this value. Set this at least to the minimum trade size of your exchange. When trading a fiat pair like USDT-x, set a whole number like 10 as <code>MIN_VOLUME_TO_BUY</code>.
</td>
</tr>
<tr>
<td><h5><code>MIN_VOLUME_TO_SELL</code></h5></td>
<td>0.001</td>
<td><em><strong>Values: numerical – represents the total value of a coins holdings in base currency.</strong></em>

<br>Sets a threshold for sell orders lower than the exchange minimum trade size. If you own less than the set amount, sell orders will not be placed and Gunbot goes into buying mode. Set this at least to the minimum trade size of your exchange.When trading a fiat pair like USDT-x, set a whole number like 10 as <code>MIN_VOLUME_TO_SELL</code>.

When you hold 0.006 (in base currency) of a coin and have set <code>MIN_VOLUME_TO_SELL</code> to 0.01, Gunbot will not try to sell your current 0.006 balance because it is below the set threshold of 0.01, instead it will place another buy order first as soon as buying are met.</td>
</tr>
<tr>
<td><h5><code>IGNORE_TRADES_BEFORE</code></h5></td>
<td>0</td>
<td><em><strong>Values: unix timestamp in milliseconds (in GMT)</strong></em>

<br>Optional parameter to force Gunbot to not consider any trades before the set timestamp. Only ever use this when you know what you are doing, and for example want to prevent RT from being started on a pair where the last sell order resulted in a loss.

Use <a href="https://currentmillis.com/" class="uri">https://currentmillis.com/</a> to convert human readable time in GMT to unix timestamps, make sure to use the timestamp in milliseconds.</td>
</tr>
<tr>
<td><h5><code>BOUGHT_PRICE</code></h5></td>
<td>none</td>
<td><em><strong>Values: numerical – represent a price in base currency.</strong></em>

<br>Only to be used as an override for pairs. Use this to manually enter the last (or average) bought price when Gunbot can no longer retrieve it from the exchange, remove the override after a sell occured. Usually Gunbot will notify you in its logs when it could not retrieve a bought price and you need to override it. 

There can be several reasons for the need to override: you deposited coins, you bought coins in a different base currency than you are currently trading, or previous buy orders happened so long ago that the exchange does not provide the order information anymore. Many exchanges don't provide order information on trades more than 30 days ago. </td>
</tr>
</tbody>
</table>




