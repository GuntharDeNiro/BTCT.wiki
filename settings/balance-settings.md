## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Balance settings

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

Balance settings define important options like how much Gunbot is allowed to invest per trade. These settings are part of a trading strategy, this way you have the flexibility to run different strategies with different balance settings.


### Balance settings parameters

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

<blockquote>Bitmex: enter the desired number of contracts for <code>TRADING_LIMIT</code>.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>TL_PERC</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represent a percentage of available base currency.</strong></em>

<br>Alternative method for setting the investment per buy order as a percentage of the available base currency at the time the trade takes place.

Any value above 0 makes Gunbot ignore <code>TRADING_LIMIT</code> and uses the set percentage instead.
For example: when set to 10, trading BTC-ALT and you have 1 BTC available at the time Gunbot places a buy order, an order of 0.1 BTC is placed.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>TL_ALLIN</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Alternative method for setting the investment per buy order to use all available base currency at the time the trade takes place.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>TRADING_FEES</code></h5></td>
<td>0.25</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>This sets the trading fees paid to the exchange. Gunbot uses this data to calculate the break-even point.

Does your exchange charge 0.25% fees per trade? Then set this to 0.25. When your exchange has different fees for different types of trades, set the average fees per trade.

Trading fees are reflected in the average bought price. Exchanges only calculate fees after the trade comes in, Gunbot needs to know about fees before the trade is sent to the exchange.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>FUNDS_RESERVE</code></h5></td>
<td>0.0001</td>
<td><em><strong>Values: numerical – represents an amount in base currency.</strong></em>

<br>Sets an amount of base currency that will not be traded. For a BTC-x pair, funds in BTC would be reserved according to this setting. For ETH- pairs ETH would be reserved, etc. It is recommended to use the same value for all pairs of the same base currency you run.

For example: when <code>FUNDS_RESERVE</code> is set to 0.5 for trading BTC-x pairs then 0.5 BTC will not be used by Gunbot.
</td>
</tr>
<tr>
<td><h5><code>KEEP_QUOTE</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – represents an amount in quote currency.</strong></em>

<br>Sets an amount of quote currency that will not be sold. For a BTC-ALT pair, a set amount of ALT will not be sold.

For example: when <code>KEEP_QUOTE</code> is set to 10 for trading BTC-BNB, then Gunbot will leave 10 BNB in your account when placing a sell order, any balance above 10 will get sold as long as it is worth more than <code>MIN_VOLUME_TO_SELL</code>.

To make sure trading continues after a sell order where an amount of quote is kept, make sure to set <code>MIN_VOLUME_TO_SELL</code> at least higher than the assumed value of the kept quote (expressed in base currency). When you do not do this, and set <code>MIN_VOLUME_TO_SELL</code> lower than the value of quote kept, Gunbot will attempt to sell again after the initial sell order (as balance is higher than <code>MIN_VOLUME_TO_SELL</code>) - which won't succeed since you only own the  amount specified in <code>KEEP_QUOTE</code>.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote></td>
</tr>
<tr>
<td><h5><code>MIN_VOLUME_TO_BUY</code></h5></td>
<td>0.001</td>
<td><em><strong>Values: numerical – represents the total value of a coins holdings in base currency.</strong></em>

<br>Sets a threshold for buy orders. Prevents orders from being placed when <code>TRADING_LIMIT</code> is lower than this value. Set this at least to the minimum trade size of your exchange. When trading a fiat pair like USDT-x, set a whole number like 10 as <code>MIN_VOLUME_TO_BUY</code>.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>MIN_VOLUME_TO_SELL</code></h5></td>
<td>0.001</td>
<td><em><strong>Values: numerical – represents the total value of a coins holdings in base currency.</strong></em>

<br>Sets a threshold for sell orders lower than the exchange minimum trade size. If you own less than the set amount, sell orders will not be placed and Gunbot goes into buying mode. Set this at least to the minimum trade size of your exchange.When trading a fiat pair like USDT-x, set a whole number like 10 as <code>MIN_VOLUME_TO_SELL</code>.

When you hold 0.006 (in base currency) of a coin and have set <code>MIN_VOLUME_TO_SELL</code> to 0.01, Gunbot will not try to sell your current 0.006 balance because it is below the set threshold of 0.01, instead it will place another buy order first as soon as buying are met.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote></td>
</tr>
</tbody>
</table>


