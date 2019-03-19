## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Autoconfig (beta)

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

With Autoconfig Gunbot can automatically scan all markets on connected exchanges, filter interesting trading pairs and add them to your setup. You can choose which one of your strategies should be used for adding pairs to your running setup.

Filters work as AND criteria. Only pairs that match all criteria are automatically added.


## Relevant settings

Following settings options are available for autoconfig.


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
<td><h5><code>BEST_CURRENCIES</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to true to enable Autoconfig.</td>
</tr>
<tr>
<td><h5><code>MERGE_AUTOCONFIG</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to true to automatically add filtered pairs to your config.</td>
</tr>
<tr>
<td><h5><code>STRATEGY</code></h5></td>
<td>?</td>
<td><em><strong>Values: string.</strong></em>

<br>Set this to the strategy name to be used when automatically adding pairs.</td>
</tr>
<tr>
<td><h5><code>MINIMUM_VOLUME_GOOD_CURRENCY</code></h5></td>
<td>?</td>
<td><em><strong>Values: numerical – represent trading volume.</strong></em>

<br>Filter setting. Set this to the minimum daily volume trading pairs must have to be included as trading pair. Depending on the exchange, volume can be expressed in base or quote.</td>
</tr>
<tr>
<td><h5><code>MINIMUM_VARIATION_SUGGEST_TRADE</code></h5></td>
<td>?</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>Filter setting. Sets the minimum variance between the last 24h low and high rates for trading pairs to be automatically added.</td>
</tr>
<tr>
<td><h5><code>DEPTH_PRESSURE_LEVEL</code></h5></td>
<td>10</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>Filter setting. Sets the minimum level of Depth Momentum Ratio for pairs to be automatically added.</td>

<br>This indicator indicates the pressure of bullish orders against the total volume, expressed as a percentage. Values above 50% indicate that more than half of the order book is on the ask side, values below 50% indicate that more than half of the order book is on the bid side.

99% means all the orders are on the ask side. 1% means that all orders are on the bid side.
</tr>
</tbody>
</table>

