## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Candlestick period

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

>[Info on candlestick patterns](https://en.wikipedia.org/wiki/Candlestick_pattern)

> **Contents:**
> 1. [Choosing the right period](#choosing-the-right-period)
> 2. [Supported period values](#supported-period-values)

## Choosing the right period

The `PERIOD` you set for candlesticks in your strategy is very important, since it has a big effect on `EMA1` and `EMA2` . This article provides a really quick overview of what the impact of `PERIOD` is. 

A single candlestick is a visualization of the opening, closing, high and low prices within a certain timeframe. The most commonly used values for this timeframe (`PERIOD`) are 5 minutes and 15 minutes. The closing price of each candlestick is used for calculating `EMA1` and `EMA2`. 

Using shorter candlesticks results in more price movement around EMA, this can be great for trading, but also be risky because you are fixated on short term trends only.

In the image below, you can see the effect on EMA (the green and red lines) when using different candlestick sizes, while keeping other variables the same.

![ema](https://user-images.githubusercontent.com/2372008/32069470-900b0cd0-ba89-11e7-93f1-fbdfa80b3001.png)

> tl;dr: Set `PERIOD` low to trade on short trends, set it higher to trade on longer trends.



## Supported period values

Gunbot supports different values for `PERIOD` for each exchange. 

Currently the following periods are supported:



![image](https://user-images.githubusercontent.com/2372008/53286202-1c757980-376b-11e9-9721-73e807febd64.png)
[Bigger image](https://user-images.githubusercontent.com/2372008/53286202-1c757980-376b-11e9-9721-73e807febd64.png)



