# Configurações de Saldo

As configurações de saldo definem opções importantes, como quanto Gunbot é permitido investir por comércio. Essas configurações fazem parte de uma estratégia de negociação, assim você tem a flexibilidade de executar diferentes estratégias com diferentes configurações de saldo.


### Parâmetros de Configurações de Saldo

<table>
<thead>
<tr class="header">
<th>Parâmetro</th>
<th>Valor padrão</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td><h5><code>TRADING_LIMIT</code></h5></td>
<td>0.002</td>
<td><em><strong>Valor: numérico - representa um valor na moeda base.</strong></em>

<br>Esse valor define o limite de negociação para cada pedido de compra. Certifique-se sempre de definir isso acima de <code>MIN_VOLUME_TO_BUY</code> e <code>MIN_VOLUME_TO_SELL</code>.

Quando você definir isso como 0.1 e trocar pares BTC-x, o Gunbot fará um pedido de compra no valor de 0.1 BTC cada vez que comprar.
Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 100 como <code>TRADING_LIMIT</code>.

<blockquote>Bitmex: insira o número desejado de contratos para <code>TRADING_LIMIT</code>.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>TL_PERC</code></h5></td>
<td>0</td>
<td><em><strong>Valor: numérico - representa uma porcentagem da moeda base disponível.</strong></em>

<br>Método alternativo para definir o investimento por ordem de compra como uma porcentagem da moeda base disponível no momento em que a negociação ocorre.

Qualquer valor acima de 0 faz o Gunbot ignorar <code>TRADING_LIMIT</code> e usa a porcentagem definida.
Por exemplo: quando definido como 10, negociando BTC-ALT e você tem 1 BTC disponível no momento em que o Gunbot faz um pedido de compra, uma ordem de 0.1 BTC é colocada.

<blockquote>Este parâmetro é irrelevante para negociação na Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>TL_ALLIN</code></h5></td>
<td>false</td>
<td><em><strong>Valor: true ou false.</strong></em>

<br>Método alternativo para definir o investimento por ordem de compra para usar toda a moeda base disponível no momento da negociação.

<blockquote>Este parâmetro é irrelevante para negociação na Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>TRADING_FEES</code></h5></td>
<td>0.25</td>
<td><em><strong>Valor: numérico - representa uma porcentagem.</strong></em>

<br>Isso define as taxas de negociação pagas à exchange. O Gunbot usa esses dados para calcular o ponto de equilíbrio.

A sua bolsa cobra taxas de 0.25% por negociação? Em seguida, defina isso para 0.25. Quando sua troca tiver taxas diferentes para diferentes tipos de negociações, defina as taxas médias por negociação.

As taxas de negociação são refletidas no preço médio de compra. As trocas só calculam as taxas após a entrada do negócio, o Gunbot precisa saber sobre as taxas antes que o negócio seja enviado para a bolsa.

<blockquote>Este parâmetro é irrelevante para negociação na Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>FUNDS_RESERVE</code></h5></td>
<td>0.0001</td>
<td><em><strong>Valor: numérico - representa um valor na moeda base.</strong></em>

<br>Define uma quantia de moeda base que não será negociada. Para um par BTC-x, os fundos no BTC seriam reservados de acordo com essa configuração. Para os pares ETH, ETH seria reservado, etc. Recomenda-se usar o mesmo valor para todos os pares da mesma moeda base que você executa.

Por exemplo: quando <code>FUNDS_RESERVE</code> é definido como 0.5 para negociação de pares BTC-x, 0.5 BTC não será usado pelo Gunbot.
</td>
</tr>
<tr>
<td><h5><code>KEEP_QUOTE</code></h5></td>
<td>0</td>
<td><em><strong>Valor: numérico - representa uma quantia em moeda de cotação.</strong></em>

<br>Define uma quantia de moeda de cotação que não será vendida. Para um par BTC-ALT, uma quantidade definida de ALT não será vendida.

Por exemplo: quando <code>KEEP_QUOTE</code> está definido como 10 para negociação de BTC-BNB, então o Gunbot deixará 10 BNB na sua conta ao fazer um pedido de venda, qualquer saldo acima de 10 será vendido, desde que valha a pena mais que <code>MIN_VOLUME_TO_SELL</code>.

Para garantir que a negociação continue após uma ordem de venda em que uma quantia de cotação é mantida, certifique-se de definir <code>MIN_VOLUME_TO_SELL</code> pelo menos acima do valor assumido da cotação mantida (expresso na moeda base). Quando você não fizer isso, e definir <code>MIN_VOLUME_TO_SELL</code> menor que o valor da cotação mantida, o Gunbot tentará vender novamente após a ordem de venda inicial (como saldo é maior que <code> IN_VOLUME_TO_SELL</code> ) - que não terá sucesso, pois você possui apenas o valor especificado em <code>KEEP_QUOTE</code>.

<blockquote>Este parâmetro é irrelevante para negociação na Bitmex.</blockquote></td>
</tr>
<tr>
<td><h5><code>MIN_VOLUME_TO_BUY</code></h5></td>
<td>0.001</td>
<td><em><strong>Valor: numérico - representa o valor total de uma participação de moedas em moeda base.</strong></em>

<br>Define um limite para ordens de compra. Impede que pedidos sejam colocados quando <code>TRADING_LIMIT</code> é menor que esse valor. Defina isso pelo menos para o tamanho mínimo de negociação de sua troca. Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 10 como <code> MIN_VOLUME_TO_BUY </code>.

<blockquote>Este parâmetro é irrelevante para negociação na Bitmex.</blockquote>
</td>
</tr>
<tr>
<td><h5><code>MIN_VOLUME_TO_SELL</code></h5></td>
<td>0.001</td>
<td><em><strong>Valor: numérico - representa o valor total de uma participação de moedas em moeda base.</strong></em>

<br>Define um limite para ordens de venda inferiores ao tamanho de troca mínimo da troca. Se você possuir menos que o valor definido, os pedidos de venda não serão feitos e o Gunbot entrará no modo de compra. Defina isso pelo menos para o tamanho mínimo de negociação de sua troca. Ao trocar um par fiduciário como USDT-x, defina um número inteiro como 10 como <code>MIN_VOLUME_TO_SELL </code>.

Quando você detém 0.006 (em moeda base) de uma moeda e definiu <code>MIN_VOLUME_TO_SELL </code> como 0.01, o Gunbot não tentará vender seu saldo atual de 0.006 porque está abaixo do limite definido de 0.01, em vez disso, ele colocará outra ordem de compra primeiro assim que as compras forem atendidas.

<blockquote>Este parâmetro é irrelevante para negociação na Bitmex.</blockquote></td>
</tr>
</tbody>
</table>


