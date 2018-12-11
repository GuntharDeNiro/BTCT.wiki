# Misc settings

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

Setting a stop limit at 60 would make sure that all holdings for a coin are sold when 60% value is lost, compared to the averaged bought price. E.g. average bought price is 100, stop limit is executed at 40 and all assets are sold.</td>
</tr>
<tr>
<td><h5><code>SL_DISABLE_BUY</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, buy orders will be disabled after a pair hits <code>STOP_LIMIT</code>.</td>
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
<td><em><strong>Values: numerical - represents time in seconds.</strong></em>

<br>Sets a timeout between two trades for a single pair, in this time no trades will be placed. Affects all trade types except stop limit orders.</td>
</tr>
<tr>
<td><h5><code>COUNT_SELL</code></h5></td>
<td>9999</td>
<td><em><strong>Values: numerical – represents a number of strategy sell orders.</strong></em>

<br>Sets a maximum number of sell orders before automatically disabling a pair.

Setting this to 5 disables the pair after 5 strategy sell orders took place (not including RT). No further trades will happen until you reenable the pair. The <code>COUNT_SELL</code> counter gets reset after a pair is reenabled.</td>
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


