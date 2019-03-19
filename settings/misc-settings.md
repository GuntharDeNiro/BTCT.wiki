## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Misc settings

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

These strategy settings allow you to control your stop limit and other uncategorized features.


### Miscellaneous settings parameters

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

Setting a stop limit at 60 would make sure that all holdings for a coin are sold when 60% value is lost, compared to the averaged bought price. E.g. average bought price is 100, stop limit is executed at 40 and all assets are sold.

When in a short margin position with a stop set to 60 and an entry at 100, the stop would hit when price reaches 160.</td>
</tr>
<tr>
<td><h5><code>SL_DISABLE_BUY</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, buy orders will be disabled after a pair hits <code>STOP_LIMIT</code>.

For margin trading, the pair will be disabled after a stop limit is hit.</td>
</tr>
<tr>
<td><h5><code>PANIC_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, all quote will be sold at market value as soon as possible. This may incur losses!

You should only enable this when you want to sell your current holdings immediately.

For margin trading, this setting will delete any open order and close any position as soon as possible. Pairs are not automatically disabled afterwards.</td>
</tr>
<tr>
<td><h5><code>TRADES_TIMEOUT</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical - represents time in seconds.</strong></em>

<br>Sets a timeout between two trades for a single pair, in this time no trades will be placed. Affects all trade types except stop limit orders.</td>
</tr>
<tr>
<td><h5><code>COUNT_SELL</code></h5></td>
<td>9999</td>
<td><em><strong>Values: numerical – represents a number of strategy sell orders.</strong></em>

<br>Sets a maximum number of sell orders before automatically disabling a pair.

Setting this to 5 disables the pair after 5 strategy sell orders took place (not including RT). No further trades will happen until you reenable the pair. The <code>COUNT_SELL</code> counter gets reset after a pair is reenabled.

<blockquote>This parameter is irrelevant for trading at Bitmex.</blockquote></td>
</tr>
<tr>
<td><h5><code>MAKER_FEES</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br><strong>Bitmex:</strong> When set to true, limit orders will placed as post only orders. If the order can be (partially) filled immediately, it will get cancelled by Bitmex.

<strong>other exchanges:</strong> When set to true, limit buy orders are placed at bid, limit sell orders are placed at ask. This increases the likelyhood that the trade is executed with maker fees.</td>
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

As soon as Gunbot can retrieve a reliable price from the exchange again, <code>BOUGHT_PRICE</code> is automatically set to <code>null</code> after it executed a buy order, this way regular trading can continue without manual intervention.

There can be several reasons for the need to override: you deposited coins, you bought coins in a different base currency than you are currently trading, or previous buy orders happened so long ago that the exchange does not provide the order information anymore. Many exchanges don't provide order information on trades more than 30 days ago. </td>
</tr>
</tbody>
</table>


### Settings for order types

On exchanges that support market orders, you can select which types of orders should be sent as limit or market. 

Supported exchanges: Binance, Bitfinex, Bitmex, Coinbase Pro, Kraken and Poloniex.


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
<td><h5><code>MARKET_BUY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, regular buy/long orders will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_SELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, regular sell/short orders will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_RTBUY</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, RT_BUY orders will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_RTSELL</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, RT_SELL orders will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_BUYBACK</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, RT Buyback orders will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_DU</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, DU orders will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_CLOSE</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, position close orders at Bitmex will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_STOP</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, position stop orders at Bitmex will be placed as market order.
</td>
</tr>
<tr>
<td><h5><code>MARKET_FOK</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, FOK orders will be placed as market order. This refers to orders placed within <code>CANCEL_ORDERS_CYCLE_CAP</code>.
</td>
</tr>
</tbody>
</table>
