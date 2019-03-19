## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Confirming indicators + advanced indicator settings

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

To further restrict trading criteria for your strategy, you can use a number of confirming indicators for regular buy and sell orders. This page describes all settings options available for confirming indicators.

Orders are placed when both the main strategy settings and confirming indicators meet the market situation. When TrailMe is used too, it must finish trailing while other conditions meet. All these conditions must occur in the same cycle.

Especially when TrailMe is used together with confirming indicators, it makes sense to not set the indicators too strict as all order criteria must happen in the same cycle for an order to be placed (strategy conditions + indicator conditions + hitting trailing stop).

Indicators in Gunbot are calculated with live data. For example for a 14 period RSI calculation, that means that the period close values for the past 13 completed candles are used, plus the live data for the current cycle.

**For margin trading, the buy side for indicator settings apply for opening long position. The sell side applies for opening short positions.**


> **Contents:**
>
> 1. [ADX](#adx)
> 2. [BTC PND protection](#btc-pnd-protection)
> 3. [EMASPREAD](#emaspread)
> 4. [MFI](#mfi)
> 5. [RSI](#rsi)
> 6. [Stochastic](#stochastic)
> 7. [StochRSI](#stochrsi)
> 8. [Advanced settings](#advanced-settings)
> 9. [Bollinger bands for Dollar cost avg](#bollinger-bands-for-dollar-cost-avg)
> 10. [Renko candles](#renko-candles)


### ADX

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
<td><h5><code>ADX_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will enable [ADX](https://www.investopedia.com/terms/a/adx.asp) as a confirming indicator, only allowing trades when the trend strong enough to meet or exceeds the set <code>ADX_LEVEL</code>. 

ADX measures both up- and downtrends, when DI+ is lower than DI- prices are moving up (these values are visible in the logs). When DI- is lower than DI+, prices are moving down. The ADX value indicates the strength of the current up- or downtrend.

A buy order is confirmed when ADX is above <code>ADX_LEVEL</code> and DI- is lower than DI+.

A sell order is confirmed when ADX is above <code>ADX_LEVEL</code> and DI- is higher than DI+.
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
</tbody>
</table>



### BTC PND protection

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
<td><h5><code>BTC_PND_PROTECTION</code></h5></td>
<td>false</td>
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
</tbody>
</table>


### EMASPREAD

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
</tbody>
</table>

### MFI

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
<td><h5><code>MFI_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only trades when both strategy conditions and <code>MFI_BUY_LEVEL</code>/<code>MFI_SELL_LEVEL</code> are met.</td>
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
</tbody>
</table>


### RSI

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
</tbody>
</table>


### Stochastic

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
<td><h5><code>STOCH_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only trades when both strategy trade conditions and <code>STOCH_BUY_LEVEL</code>/<code>STOCH_SELL_LEVEL</code> are met.

If you only want to use this indicator for buying or selling, but not both, then set the side you don't want to use to -1001.</td>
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
</tbody>
</table>


### StochRSI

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
<td><h5><code>STOCHRSI_ENABLED</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will make sure Gunbot only trades when both strategy trade conditions and <code>STOCHRSI_BUY_LEVEL</code>/<code>STOCHRSI_SELL_LEVEL</code> are met.

If you only want to use this indicator for buying or selling, but not both, then set the side you don't want to use to -1001.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_METHOD</code></h5></td>
<td>oscillator</td>
<td><em><strong>Values: oscillator or cross.</strong></em>

<br>Sets the method for using StochRSI. See <code>STOCHRSI_BUY_LEVEL</code> and <code>STOCHRSI_SELL_LEVEL</code> for detailed describtions of both methods.
</td>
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

<code>STOCHRSI_METHOD</code> = oscillator: when set to 0.8, sell orders will only be placed when StochRSI is 0.8 or higher.

<code>STOCHRSI_METHOD</code> = cross: when set to 0.8, sell orders will only be placed when StochRSI crosses under 0.8.</td>
</tr>
<tr>
<td><h5><code>STOCHRSI_LENGTH</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want to use for calculating StochRSI.
</td>
</tr>
</tbody>
</table>

## Advanced settings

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
<td><h5><code>EMA_LENGTH</code></h5></td>
<td>50</td>
<td><em><strong>Values: numerical, represents a number of candlestick periods.</strong></em>

<br>Set this to the number of candlestick periods you want be available for calculating EMA1 and EMA2.
</td>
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


## Bollinger bands for Dollar cost avg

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
<td><h5><code>SMAPERIOD</code></h5></td>
<td>50</td>
<td><em><strong>Values: numerical – represents a number of candlesticks.</strong></em>

<br>This defines the number of periods used for calculating Bollinger Bands. Only used when <code>DU_METHOD</code> is set to HIGHBB.</td>
</tr>
<tr>
<td><h5><code>STDV</code></h5></td>
<td>2</td>
<td><em><strong>Values: numerical (recommended: between 1.9 and 2.1) - represents a multiplier value used in the bollinger bands calculation.</strong></em>

<br>This value defines the multiplier used for calculating Bollinger Bands. Only used when <code>DU_METHOD</code> is set to HIGHBB.</td>
</tr>
</tbody>
</table>


### Renko candles
![image](https://user-images.githubusercontent.com/2372008/51115276-13a69500-1808-11e9-85b9-b221ef2cddeb.png)
https://www.tradingview.com/wiki/Renko_Charts

Renko candles can be used with the ichimoku-margin strategy. 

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
<td><h5><code>USE_RENKO</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Setting this to true will enable the use of renko candles, instead of regular candles.
</tr>
<tr>
<td><h5><code>RENKO_PERIOD</code></h5></td>
<td>15</td>
<td><em><strong>Values: numerical.</strong></em>

<br>Sets which regular candle size is used as input for renko candles. Make sure to set <code>PERIOD</code> to the same value as <code>RENKO_PERIOD</code>.
</td>
</tr>
<tr>
<td><h5><code>RENKO_BRICK_SIZE</code></h5></td>
<td>0.0001</td>
<td><em><strong>Values: numerical.</strong></em>

<br>Defines the brick size for each candle.

For example, when set to 1 on a pair with USD as base currency, each renko candle will represent a price change of at least 1 USD. 

If you are unfamiliar with renko charts, it's recommended to first set the brick size to the smallest possible step, for example 1 USD or 0.00000001 BTC, and see what effect it has on the chart (do keep the chart open a while to check how new price movements get visualized). Then keep increasing the brick size until you get a good feeling of how the chart behaves.
</td>
</tr>
<tr>
<td><h5><code>RENKO_ATR</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Enable this to dynamically adjust brick size based on the average true range (ATR).

For fiat pairs, 1 pip equals 1 cent. For crypto, 1 pip equals 1 satoshi.</td>
</tr>
</tbody>
</table>
