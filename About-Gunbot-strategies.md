# Using and combining Gunbot strategies

Gunbot has six different strategies that can be used to trade: most of these can be freely combined, where one strategy is being used for buying, and another for selling. 



| Strategy   | Description (short)                      |
| ---------- | ---------------------------------------- |
| `gain`     | Buy at a percentage below EMA, sell when your set gain is reached. |
| `stepgain` | Like gain, but after hitting initial buy or sell level, a trend watcher will check if prices will further decrease or increase - making sure to only buy or sell when the trend reverses . |
| `bb`       | Buy and sell at configurable points between the lower and upper Bollinger Bands. |
| `bbrsi`    | Combine Bollinger Bands with the Relative Strength Index, to only buy or sell when pairs are oversold or overbought. |
| `pp`       | Set a fixed buy and sell price, perfect for coins that stay withing a predictable price range. |
| `tssl`     | Trailing Stop / Stop Limit: a moving range for buying and selling, trailing optimal buy and sell levels. |



Settings for strategies are global, and apply to all pairs that you set to run on this strategy. When you need to make changes in the strategy settings for individual pairs, you can configure this using overrides in the pair setup (more on this below).



> **Contents:**
>
> 1. [All strategy combinations](#strategies-and-combining-them)
> 2. [Using Overrides](#using-overrides)



## Strategies and combining them

Each combination of strategies has its own section in the config file. If you want to use a combination of settings, pick the right one and proceed to configure the relevant parameters.

The following combinations can be used, each has its own section in the config file: 

- **bb** – pure bollinger bands
- **gain** – pure gain
- **pp** – pure pingpong
- **stepgain** – pure stepgain
- **tssl** - trailing stop / stop limit
- **bbrsi** - Bollinger Bands and Relative Strenght Index combined
- **bbgain** – buy using Bollinger Bands, sell with gain
- **gainbb** – buy with gain, sell with Bollinger Bands
- **bbstepgain** - buy using Bollinger Bands, sell with gain
- **stepgainbb** – buy using stepgain, sell using Bollinger bands
- **bbpp** - buy using Bollinger Bands, sell with pingpong
- **ppbb** – buy with pingpong, sell with Bollinger Bands
- **gainstepgain** – buy with gain, sell with stepgain
- **stepgaingain** - buy with stepgain, sell with gain
- **gainpp** – buy with gain, sell with pp
- **ppgain** – buy with pingpong, sell with gain
- **stepgainpp** – buy with stepgain, sell with pp
- **ppstepgain** – buy with pingpong, sell with stepgain




## Using overrides

On pair level you can define exceptions for parts of a strategy. You could for example use a higher `TRADING_LIMIT` on a pair that you see particular potential in. The following example does just that.



```json
"BTC-ADA": {
	"strategy": "stepgain",
	"override": {
                "BTC_TRADING_LIMIT": 9000.00,
                 },
```
