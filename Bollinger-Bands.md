# Bollinger Bands (bb)

>[Info on Bollinger Bands] (https://en.wikipedia.org/wiki/Bollinger_Bands)

Bollinger Bands indicate relative high and low prices, using this information you can thus buy relatively low and sell relatively high. With this strategy you can configure at which percentage from the lower Bollinger Band Gunbot should buy, and at which percentage from the upper Bollinger Band a sell order should be placed.  Bollinger Bands are referred to as `bb` in the config.js file.

This strategy is often combined with Stepgain, with bb as the buying strategy, then selling with stepgain.



> The formula for the Bollinger Bands as calculated by Gunbot is:
> Middle Band = SMAPERIOD simple moving average (SMA)
> Upper Band = Middle Band + (SMAPERIOD standard deviation of price x STDV)
> Lower Band = Middle Band - (SMAPERIOD standard deviation of price x STDV)




>[BB tuner (thanks @allanster!)](https://gunthy.org/forum/index.php/topic,1788.0.html)




## Relevant indicators

![bb-strategy-detail](https://user-images.githubusercontent.com/2372008/31969233-2cebf586-b914-11e7-98a0-49471b29051a.png)



## Relevant settings

Following settings options are available for `bb`



| Parameter            | Default value | Description                              |
| -------------------- | ------------- | ---------------------------------------- |
| `TRADING_LIMIT`      | 0.001         | *Values: numerical – represent an amount in primary trading currency.* This value defines the trading limit for buy orders placed by Gunbot. The default value of 0.001 would place maximum orders of 0.001 BTC when used on a BTC_x pair. |
| `PERIOD`             | 5             | *Values: 1 / 5 / 15 / 30 / 60* – represents candlestick size in minutes |
| `BUY_LEVEL`          | 0.1           | *Values: numerical – represent a percentage.* Relevant: when gain is used as buying strategy – also acts as global protection against buying above EMA for other strategies. This setting can be used as protection against buying above EMA. The default value of 0.1% will prevent the bot from buying when the price is not at least >0.1 % under the lowest EMA. |
| `GAIN`               | 0.6           | *Values: numerical – represents a percentage.* Used as a safety setting, defining the minimum gain of all your trades. |
| `EMA1`               | 24            | *Values: numerical – represents an amount of candlesticks.* Set this to the amount of candlesticks you want to use for your long EMA calculation. The closing price for each candle is used in the EMA calculation. For example: when you set PERIOD to 5, and want to have 2h for long EMA – you need to set EMA1 to 24 (24 * 5 mins). |
| `EMA2`               | 12            | *Values: numerical – represents an amount of candlesticks.* Set this to the amount of candlesticks you want to use for your short EMA calculation. The closing price for each candle is used in the EMA calculation. For example: when you set PERIOD to 5, and want to have 1h for short EMA – you need to set EMA2 to 12 (12 * 5 mins). |
| `HIGH_BB`            | 45            | *Values: numerical – represents a percentage.* Relevant: when bb is used as selling strategy & when DOUBLE_UP is activated. This sets the target for selling with bb as selling strategy. The bot will sell when the price hits a point 40% from HIGH_BB. |
| `LOW_BB`             | 45            | *Values: numerical – represents a percentage.* Relevant: only when bb is used as buying strategy. This sets the target for buying with bb as buying strategy. The bot will buy when the price hits a point 40% from LOW_BB. |
| `STDV`               | 2             | *Values: numerical (recommended: between 1.9 and 2.1)* – represents a multiplier value used in the bollinger bands calculation. Relevant: when using bb as buying or selling strategy & when DOUBLE_UP is activated. This value defines the multiplier used for calculation of the lower and upper bollinger bands. |
| `SMAPERIOD`          | 50            | *Values: numerical – represents a number of candlesticks.* This parameter defines the amount of periods to be used for the simple moving average calculation. Set this value to the value used to chart on the exchange. If you want to use SMA 50 on the exchange charts, set this value to 50. |
| `PANIC_SELL`         | false         | *Values: true or false.* When set to true, all coins will be sold at market value. This can incur losses! |
| `DOUBLE_UP`          | false         | *Values: true or false.* When set to true, DOUBLE_UP will try to get rid of bags by averaging down. Works on all strategies. No limit is set for buy orders placed when averaging down, make sure you have enough of your primary currency available. Gunbot will start averaging down a bag when the upper Bollinger Band drops below bought price, and will buy again when upper Bollinger Band drops below average buy price.|
| `DOUBLE_UP_CAP`      | 1             | *Values: numerical - represents a ratio.* This defines the ratio to the pairs balance to be used for each consecutive buy when doubling up. Setting it to 0.5 would mean it uses a 0.5:1 ratio for averaging down. It is recommended to set this as high as you can afford, to increase your chance to actually average down and sell at profit. Example with ratio of 1: initial buy of 100 LTC, first double up buy order is 100 LTC, second will be 200 LTC, then 400 LTC, etc. Example with 0.5 ratio: initial buy of 100 LTC, first double up buy order is 50 LTC, then 75 LTC, then 112.5 LTC.|
| `TSSL`               | true          | *Values: true or false.* Used to enable the use of trailing stop / stop loss. Setting this to true basically overrules your `STOP_LIMIT` settings, and could override your sell strategy. |
| `TSSL_RANGE`         | 0.6           | *Values: numerical – represents a range expressed as a percentage.* The range sets a lower and upper boundary respective to your bought price, whichever is reached first will trigger an action. When the lower boundary is hit, a sell order will be placed (similar to stop limit). When the upper boundary is hit, the range moves up to the new value. Example: you bought at 100, and set `TSSL_RANGE` at 0.5, the lower boundary will be 95, the higher 105. If 95 is hit, a sell order will be placed. When 105 would be reached, a new trailing range of 100 to 110 would be set, allowing you to trail prices trending upwards in relatively safe way. |
| `TSSL_PROFIT_ONLY`   | true          | *Values: true or false.*  Setting this to true will enable `TSSL` only after reaching the profit target of your strategy, enabling you to trail profits even further, with a limited risk. |
| `STOP_LIMIT`         | 60            | *Values: numerical – represents a percentage.* Sets a stop limit to sell a coin at a calculated loss. Setting a stop limit at 60 would cause that all balance for a coin is being sold when the current price is >60% lower than bought price. After a stop limit sell order has been placed, no further buy orders will be placed until the price reaches a point again that is above the level of that of the sell order, thus preventing a negative spiral where a rebuy would occur soon after hitting stop limit, because the price keeps dropping. |
| `BUY_ENABLED`        | true          | *Values: true or false.* Set this to false to prevent Gunbot from placing buy orders. |
| `MIN_VOLUME_TO_BUY`  | 0.0001        | *Values: numerical – represents the total value of a coins holdings in primary currency.* Sets a threshold for buy orders. If you own less than the set amount, buy orders will still be placed. This prevents owning very small quantities (dust) blocking buy orders. |
| `MIN_VOLUME_TO_SELL` | 0.0001        | *Values: numerical – represents the total value of a coins holdings in primary currency.* Sets a threshold for sell orders. If you own less than the set amount, sell orders will not be placed and the bot goes into buying mode again. |
