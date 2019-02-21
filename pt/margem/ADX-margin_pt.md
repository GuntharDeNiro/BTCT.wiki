# ADX (margin)

Esta página descreve como a negociação de margem na Bitmex funciona com a estratégia [[ADX | ADX]]. Os gatilhos para negociações são ligeiramente diferentes do que na mesma estratégia para negociação regular. 


> **Conteúdo:**
> 1. [Como trabalhar com essa estratégia](#como-trabalhar-com-essa-estratégia)
> 2. [Parâmetros de estratégia](#parâmetros-de-estratégia)
> 3. [Configurações de Margem](#configurações-de-margem)
> 4. [Configurações de Compra](#configurações-de-compra)
> 5. [Configurações de Venda](#configurações-de-venda)
> 6. [Configurações de Saldo](#configurações-de-saldo)
> 7. [Configurações de Indicadores](#configurações-de-indicadores)
> 8. [Configurações de DCA](#configurações-de-dca)
> 9. [Configurações de Reversal TRading](#configurações-de-reversal-trading)
> 10. [Configurações de TrailMe](#configurações-de-trailme)
> 11. [Configurações Miscelânea](#configurações-de-miscelânea)
> 12. [Placeholders](#placeholders)



## Como trabalhar com essa estratégia

O comportamento esperado para a negociação de margem com o Gunbot é que ele abrirá uma posição, seja longa ou curta, e fechará essa posição quando a meta for atingida. Quando um stop é atingido antes de fechar lucrativamente um negócio, o Gunbot fará uma ordem de stop com perda. Depois de fechar uma posição, Gunbot voltará a olhar para abrir uma nova posição longa ou curta. O Gunbot não irá adicionar posições abertas existentes.

Por favor, não adicione ou reduza manualmente as posições abertas pelo Gunbot, a menos que você pare de executar o Gunbot nesse par de negociação até que você tenha fechado essa posição.

### Long / Buy
Uma posição longa é aberta quando DI- é menor que DI + e ADX está acima de <code>ADX_LEVEL</code>.

### Short / Sell
Uma posição curta é aberta quando DI- é maior que DI + e ADX está acima de <code>ADX_LEVEL</code>.

### Close
Uma posição é fechada quando o desejado <code>ROE</code> é atingido.

### Stop
Uma posição é fechada com perda quando <code>STOP_LIMIT</code> é atingido.



## Parâmetros de estratégia

As opções de configurações a seguir estão disponíveis para `ADX` e podem ser definidas no configurador de estratégias da GUI ou na seção de estratégias do arquivo config.js.


Essas configurações são globais e se aplicam a todos os pares que executam essa estratégia. Quando você quiser que um parâmetro específico seja diferente para um ou mais pares, use [[override|Sobre-as-estratégias-do-Gunbot_pt#usando-substituições-overrides]] no nível do par.


Usando os parâmetros `BUY_METHOD` e `SELL_METHOD` você pode combinar diferentes métodos de compra e venda. Esta página de estratégia assume que `BUY_METHOD` e`SELL_METHOD` estão definidos como `ADX`. Os valores aceitos são todos os nomes de estratégia listados [[aqui|Sobre-as-estratégias-do-Gunbot_pt]].


### Configurações de margem

As configurações de margem controlam as configurações como alavancagem e a meta para o ROE.
Estes parâmetros são relevantes quando se usa `ADX` como método de compra e/ou venda.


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
<td><h5><code>ROE</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>This sets the target for closing a position. ROE is measured as a percentage from the opening rate of a position, leverage and fees are not taken into consideration.
</td>
</tr>
<tr>
<td><h5><code>LEVERAGE</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical – between 0 and 100</strong></em>

<br>For margin trading only. Sets the leverage for opening any position. Setting 0 places the order with cross margin.
</td>
</tr>
<tr>
<td><h5><code>ROE_TRAILING</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Use this to enable tssl-style trailing for ROE.</td>
</tr>
<tr>
<td><h5><code>ROE_LIMIT</code></h5></td>
<td>1</td>
<td><em><strong>Values: numerical – represent a percentage of ROE.</strong></em>

<br>This sets the range for ROE trailing. Setting a range of 5% at a ROE target of 1 would set an initial range between 0.95 and 1.05. As long as ROE keeps increasing, the range moves along with ROE. As soon as ROE start decreasing, the lower range gets frozen. A close order is placed when ROE crosses the lower limit.</td>
</tr>
<tr>
<td><h5><code>PRE_ORDER</code></h5></td>
<td>false</td>
<td><em><strong>Values: true or false.</strong></em>

<br>When set to true, limit orders will placed at a configurable rate beyond the best bid/ask price to get ahead of the order book.</td>
</tr>
<tr>
<td><h5><code>PRE_ORDER_GAP</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical - represents a percentage.</strong></em>

<br>Sets the gap between the best bid/ask price in the orderbook and the rate at which a limit order gets placed. Long orders are placed at ask + gap. Short orders are placed at bid - gap.

It is possible to use negative values, this will increase the chance of receiving maker fees.

Example when set to 1 and a buy signal occurs at an ask price of 100: a limit order gets placed at a rate of 101.
When set to -1 and a buy signal occurs at an ask price of 100: a limit order gets placed at a rate of 99.</td>
</tr>

</tbody>
</table>


### Compre configurações

As configurações de compra são o gatilho principal para abrir posições longas.
Esses parâmetros controlam a execução de ordens de compra ao usar `ADX` como método de compra.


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
<td><h5><code>BUY_ENABLED</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to false to prevent Gunbot from placing buy orders. Affects all types of buy orders.
</td>
</tr>
<tr>
<td><h5><code>NBA</code></h5></td>
<td>0</td>
<td><em><strong>Values: numerical, represents a percentage</strong></em>

<br>"Never Buy Above". Use this to only allow buy orders below the last sell rate. This sets minimum percentage difference between the last sell order and the next buy. The default setting of 0 disables this option.

When set to 1, Gunbot will only place a buy order when the strategy buy criteria meet and price is at least 1% below the last sell price.
</td>
</tr>

</tbody>
</table>




### Sell settings

As configurações de venda são o gatilho principal para abrir posições curtas.
Esses parâmetros controlam a execução de ordens de venda ao usar `ADX` como método de venda.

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
<td><h5><code>SELL_ENABLED</code></h5></td>
<td>true</td>
<td><em><strong>Values: true or false.</strong></em>

<br>Set this to false to prevent Gunbot from placing sell orders. Affects all types of sell orders.</td>
</tr>



</tbody>
</table>



### Configurações de saldo

[[Ir para configurações de saldo|balance-settings_pt]]

### Configurações do indicador

#### Indicadores relevantes para negociação com `ADX`

Essas configurações têm um efeito direto na negociação com o `ADX`.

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

<br>Isso define o período de velas usado para negociação, isso afeta todos os indicadores dentro da estratégia. Use apenas [[valores suportados|Período-de-Candlesticks_pt#valores-de-período-suportados]].

Definir um período curto permite negociar em tendências mais curtas, mas esteja ciente de que elas serão mais ruidosas do que períodos mais longos.

</td>
</tr>
<tr>
<td><h5><code>ADX_LEVEL</code></h5></td>
<td>25</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Sets the minimum trend level that needs to be reached for orders to be allowed. This affects both buy and sell orders.

When set to 25, trades will be placed as soon as ADX is 25 or higher.</td>
</tr>
<tr>
<td><h5><code>DI_PERIOD</code></h5></td>
<td>14</td>
<td><em><strong>Values: numerical, ranging between 1 and 99.</strong></em>

<br>Sets the number of candles used to calculate ADX.</td>
</tr>


</tbody>
</table>



#### Confirmando indicadores + configurações avançadas do indicador

[[Ir para indicadores de confirmação|indicadores de confirmação]]




### Configurações do avg de custo do dólar

A DCA não tem intenção de ser usada para negociação de margem.

### Configurações de negociação de reversão

RT não tem a intenção de ser usado para negociação de margem.





### Configurações do TrailMe

A TrailMe não pretende ser usada para negociação de margem.

### Configurações diversas

[[Ir para configurações misc | | configurações miscs]]

### Placeholders

Os seguintes parâmetros em <code>config.js</code> não têm nenhuma função para esta estratégia e agem como placeholders.

| Parameter | Description |
| --------- | ------------ |
| `ADX_ENABLED` | Placeholder. |
| `ATRX` | Placeholder. |
| `ATR_PERIOD` | Placeholder. |
| `BUYLVL1` | Placeholder. |
| `BUYLVL2` | Placeholder. |
| `BUYLVL3` | Placeholder. |
| `BUYLVL` | Placeholder. |
| `BUY_LEVEL` | Placeholder. |
| `BUY_RANGE` | Placeholder. |
| `DISPLACEMENT` | Placeholder. |
| `DOUBLE_CHECK_GAIN` | Placeholder. |
| `FAST_SMA` | Placeholder. |
| `GAIN` | Placeholder. |
| `HIGH_BB` | Placeholder. |
| `ICHIMOKU_PROTECTION` | Placeholder. |
| `KIJUN_BUY` | Placeholder. |
| `KIJUN_CLOSE` | Placeholder. |
| `KIJUN_PERIOD` | Placeholder. |
| `KIJUN_SELL` | Placeholder. |
| `KIJUN_STOP` | Placeholder. |
| `KUMO_BUY` | Placeholder. |
| `KUMO_CLOSE` | Placeholder. |
| `KUMO_SELL` | Placeholder. |
| `KUMO_SENTIMENTS` | Placeholder. |
| `KUMO_STOP` | Placeholder. |
| `LONG_LEVEL` | Placeholder. |
| `LOW_BB` | Placeholder. |
| `MACD_LONG` | Placeholder. |
| `MACD_SHORT` | Placeholder. |
| `MACD_SIGNAL` | Placeholder. |
| `MEAN_REVERSION` | Placeholder. |
| `PP_BUY` | Placeholder. |
| `PP_SELL` | Placeholder. |
| `RENKO_ATR` | Placeholder. |
| `RENKO_BRICK_SIZE` | Placeholder. |
| `RENKO_PERIOD` | Placeholder. |
| `SELLLVL1` | Placeholder. |
| `SELLLVL2` | Placeholder. |
| `SELLLVL3` | Placeholder. |
| `SELLLVL` | Placeholder. |
| `SELL_RANGE` | Placeholder. |
| `SENKOUSPAN_PERIOD` | Placeholder. |
| `SHORT_LEVEL` | Placeholder. |
| `SLOW_SMA` | Placeholder. |
| `TAKE_BUY` | Placeholder. |
| `TBUY_RANGE` | Placeholder. |
| `TENKAN_BUY` | Placeholder. |
| `TENKAN_CLOSE` | Placeholder. |
| `TENKAN_PERIOD` | Placeholder. |
| `TENKAN_SELL` | Placeholder. |
| `TENKAN_STOP` | Placeholder. |
| `TP_PROFIT_ONLY` | Placeholder. |
| `TP_RANGE` | Placeholder. |
| `TSSL_TARGET_ONLY` | Placeholder. |
| `USE_RENKO` | Placeholder. |