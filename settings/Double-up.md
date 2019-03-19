## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Double Up

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

Double Up (DU) is a Gunbot feature to automatically average down assets, bringing down the average cost per unit when prices drop after a regular buy order.

By bringing the average price per unit down, the price to exit the trade profitably gets lower.
Of course, the obvious risk of averaging down is investing more in units that already dropped in price. Use this feature carefully.

> Use the [DU guestimator sheet](https://docs.google.com/spreadsheets/d/1fTqYl-KkqYo1bCTQm1CoS1PcSoWW-oBFf2iLfXYFKyk) to simulate your DU settings. Feel free to make a copy of the file. Thanks [Trashdog01](https://telegram.me/Trashdog01)!


> **Contents:**
> 1. [How it works](#how-it-works)
> 2. [Relevant settings](#relevant-settings)


## How it works

Below is an example of using Double up. The relevant settings used in the example would be:

- <code>DU_METHOD</code> set to <code>HIGHBB</code>. With this method each DU buy is triggered when the upper Bollinger Band crosses down the last buy price.
- <code>DOUBLE_UP_CAP</code> set to 1. Each DU buy is for 1:1 the amount of quote units already owned.
- <code>DU_CAP_COUNT</code> set to 2. A maximum of two DU buys are allowed.
- <code>DU_BUYDOWN</code> set to 1. The minimum required price difference for a DU buy compared to the buy price of the previous order.


![double-up](https://user-images.githubusercontent.com/2372008/43907676-55eda770-9bf6-11e8-8124-60fb0d8d893d.PNG)
*Note that this example is kept simple intentionally, the amounts do not reflect real trades.*

Taking the example above, this is an overview of the buy orders made - notice how the average price per unit moves down after each DU buy:

<table>
<thead><tr class="tableizer-firstrow"><th></th>
<th><strong>Units</strong></th>
<th><strong>Price per unit</strong></th>
<th><strong>Invested (cumulative)</strong></th>
<th><strong>Avg Price per Unit</strong></th></tr></thead><tbody>
 <tr><td><strong>Buy</strong></td><td>100</td><td>12.500</td><td>1.250.000</td><td>12500</td></tr>
 <tr><td><strong>DU Buy 1</strong></td><td>100</td><td>10.800</td><td>2.330.000</td><td>11650</td></tr>
 <tr><td><strong>DU Buy 2</strong></td><td>200</td><td>8.090</td><td>3.948.000
</td><td>9870</td></tr>
</tbody></table>

The resulting sell order would have profitably sold all available units at a much lower price than the initial buy order:

<table>
<thead><tr class="tableizer-firstrow"><th></th>
<th><strong>Units</strong></th>
<th><strong>Price per unit</strong></th>
<th><strong>Proceeds</strong></th>

 <tr><td><strong>Sell</strong></td><td>400</td><td>10.000</td><td>4.000.000</td></tr>
</tbody></table>

Configurable options for averaging down are:

- **Buydown:** A minimum price difference between the last buy and next DU buy. Regardless which DU method is picked, buydown must be reached for a DU buy.
- **DU method:** **HIGHBB** as shown above, **RSI** where DU buys are only placed within a configurable RSI range, a **numerical** value defining a percentage price drop compared to the last bought price. 
- **Ratio:** Defines how much extra quote units are bought for each DU buy. 
- **Frequency:** How many DU buy orders are allowed. 
- **Trailing:** DU buy orders can optionally use trailing. 




> **Warning:**
>
> Double Up can invest large amounts of base currency Be careful about the set ratio and frequency, make sure you have enough free funds.


## Relevant settings

Following settings options are available Double Up. 

Reversal trading is available in most Gunbot strategies, on each strategy page you'll find an overview with only the relevant settings for that strategy.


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
<td><em><strong>Values: HIGHBB, RSI or numerical (expressing a percentage)</em>. 

<br>This sets the trigger for placing buy orders with double up. 

When set to <strong>HIGHBB</strong> Gunbot will start averaging down a bag when the actual upper Bollinger Band drops below bought price (not the distance from it as set in <code>HIGH_BB</code>) and the current price is a percentage below last bought price, as set in <code>DU_BUYDOWN</code>.

When set to <strong>RSI</strong>, buy orders will only be placed when the set <code>RSI_BUY_LEVEL</code> is reached and the current price is a percentage below last bought price, as set in <code>DU_BUYDOWN</code>.

When set to a <strong>numerical</strong> value like 2, buy orders will be placed when the price drops by 2% compared to the last bought price. Keep in mind that <code>DU_BUYDOWN</code> must still be reached when using numerical values for <code>DU_METHOD</code>.</td>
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
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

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


Double up depends on several TrailMe settings to reach better entry points. The relevant settings are listed below.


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
<td><h5><code>TRAIL_ME_DU</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing for double up orders.</td>
</tr>
<tr>
<td><h5><code>TRAIL_ME_BUY_RANGE</code></h5></td>
<td>0.5</td>
<td><em><strong>Values: numerical – represent a percentage.</strong></em>

<br>This sets the buy range for TrailMe. Setting a range of 0.5% at a starting price of 0.1 would set a range between 0.0995 and 0.1005. As long as prices keep moving downwards, the range moves down along with the price. As soon as prices start going upward, the range freezes and a buy order is placed when the price crosses the upper boundary of the range. </td>
</tr>
</tbody>
</table>
