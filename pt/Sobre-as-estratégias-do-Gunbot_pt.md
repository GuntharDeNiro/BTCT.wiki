# Usando e combinando as estratégias do Gunbot

Uma estratégia no Gunbot é uma coleção de configurações que podem ser atribuídas a um ou mais pares de negociação. Esses pares serão negociados de acordo com as configurações atribuídas. Os fatores mais importantes de uma estratégia são os métodos de compra e venda, que definem a lógica das ordens de compra e venda.

Gunbot tem 15 métodos diferentes para executar ordens de compra e venda. Estes podem ser combinados livremente, onde um método está sendo usado para comprar e outro para vender.

Cada método tem seu próprio artigo wiki descrevendo a lógica exata e explicando todos os parâmetros estratégicos disponíveis.

> **Conteúdo:**
>
> 1. [[Métodos de negociação|Sobre-as-estratégias-do-Gunbot_pt#métodos-de-negociação]]
> 2. [[Proteções|Sobre-as-estratégias-do-Gunbot_pt#proteções]]
> 3. [[Usando substituições|Sobre-as-estratégias-do-Gunbot_pt#usando-substituições-overrides]]
> 4. [[Nomeação de estratégia|Sobre-as-estratégias-do-Gunbot_pt#nomeação-de-estratégia]]

## Métodos de Negociação

_Os nomes dos métodos diferenciam maiúsculas de minúsculas._


| Método | Descrição curta
| --- | ---
| `ADX` | **Índice direcional médio (Average Directional Index)**: usa o indicador ADX para negociar somente quando as tendências são fortes o suficiente.
| `ATRTS` | **Average True Range Trailing Stop**: usa o indicador ATR para medir as mudanças de volatilidade e negociar em um trailing stop.
| `bb` | **Bandas de Bollinger**: compre e venda em pontos configuráveis ​​entre as Bandas de Bollinger inferiores e superiores.
| `BBTA` | **Bandas de Bollinger (TA)**: compre e venda após uma reentrada em pontos configuráveis ​​entre as Bandas de Bollinger inferiores e superiores.
| `EMASPREAD` | **EMA spread**: usa o spread entre a EMA lenta e rápida para negociar quando a direção do preço muda.
| `emotionless` | **Emotionless (Sem emoção)**: Um estratégia ‘fechada’. Não há parâmetros estratégicos configuráveis. Perfeito para os traders inexperientes.
| `gain` | **Ganho**: compre em uma porcentagem abaixo da EMA, venda quando seu ganho definido for atingido.
| `ichimoku` | **Ichimoku**: algoritmo de negociação baseado no indicador de nuvem Ichimoku.
| `MACD` | **Média móvel de convergência/divergência**: usa o indicador MACD para negociar quando o momento muda.
| `MACDH` | **Histograma de convergência/divergência média móvel**: usa o histograma MACD para trocar quando o momento muda.
| `pp` | **Pingue-pongue**: defina um preço fixo de compra e venda, perfeito para moedas que permaneçam dentro de uma faixa de preço previsível.
| `stepgain` | **Passo a passo**: como `gain`, mas depois de atingir o nível inicial de compra ou venda, um observador de tendências verificará se os preços irão diminuir ou aumentar ainda mais - certificando-se de comprar ou vender apenas quando a tendência se reverter.
| `SMACROSS` | **Cruzamentos de média móvel simples**: usa cruzamentos de SMA rápido e lento para negociar quando a direção do preço muda.
| `tssl` | **Trailing Stop/Stop Limit**: usa uma faixa móvel em torno dos preços de mercado para compra e venda, rastreando níveis ideais de compra e venda.
| `tsa` | Análise de séries temporais (Time series analysis): tenta prever preços futuros e negociações em reversões de tendências previstas.

**Os nomes de estratégias diferenciam maiúsculas de minúsculas.**

Tenha em mente que nem todas as combinações de métodos de compra/venda são uma boa combinação para usar junto com certos indicadores de confirmação.

Por exemplo, usando `MACD`, que dispara apenas em ciclos onde a linha MACD cruza a linha de sinal, junto com o estocástico (no modo cruzado, que também dispara apenas em ciclos com um indicador cruzado), pois o indicador de confirmação é uma combinação ruim porque tanto MACD quanto estocástico deve atravessar no mesmo ciclo - reduzindo muito as suas oportunidades de trade.

## Proteções

Os métodos de venda baseados em indicadores geralmente não têm proteção contra a venda abaixo do ponto de equilíbrio. Alguns métodos de compra permitem a compra de pirâmide.

Veja a tabela abaixo para detalhes sobre proteções/restrições por método.

### Trading Regular
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Método</th><th>Permite compra piramidal?</th><th>Proteção contra compra acima da EMA?</th><th>Proteção contra venda abaixo do ponto de break-even?</th></tr></thead><tbody>
 <tr><td><code>ADX</code></td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td><code>ATRTS</code></td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td><code>bb</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>BBTA</code></td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td><code>EMASPREAD</code></td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td><code>emotionless</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>gain</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>ichimoku</code></td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td><code>MACD</code></td><td>yes</td><td>no</td><td>no</td></tr>
 <tr><td><code>MACDH</code></td><td>yes</td><td>no</td><td>no</td></tr>
 <tr><td><code>pp</code></td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td><code>SMACROSS</code></td><td>yes</td><td>no</td><td>no</td></tr>
 <tr><td><code>stepgain</code></td><td>no</td><td>yes</td><td>yes</td></tr>
 <tr><td><code>tsa</code></td><td>no</td><td>no</td><td>yes</td></tr>
 <tr><td><code>tssl</code></td><td>no</td><td>yes</td><td>yes</td></tr>
</tbody></table>


### Margin trading

<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Method</th><th>Requires <code>LONG_LEVEL</code> / <code>SHORT_LEVEL</code> confirmation?</th></tr></thead><tbody>
 <tr><td>ADX</td><td>no</td></tr>
 <tr><td>ATRTS</td><td>no</td></tr>
 <tr><td>bb</td><td>yes</td></tr>
 <tr><td>BBTA</td><td>no</td></tr>
 <tr><td>EMASPREAD</td><td>no</td></tr>
 <tr><td>emotionless</td><td>yes</td></tr>
 <tr><td>gain</td><td>yes</td></tr>
 <tr><td>ichimoku</td><td>no</td></tr>
 <tr><td>MACD</td><td>no</td></tr>
 <tr><td>MACDH</td><td>no</td></tr>
 <tr><td>pp</td><td>no</td></tr>
 <tr><td>SMACROSS</td><td>no</td></tr>
 <tr><td>stepgain</td><td>yes</td></tr>
 <tr><td>tsa</td><td>no</td></tr>
 <tr><td>tssl</td><td>yes</td></tr>
</tbody></table>




## Usando substituições (overrides)

As configurações das estratégias são globais e se aplicam a todos os pares definidos para serem executados nessa estratégia. Quando você precisar fazer alterações nas configurações de estratégia para pares individuais, você pode configurá-lo usando substituições na configuração do par.

No nível de par, você pode definir exceções para partes de uma estratégia. Você poderia, por exemplo, usar um `TRADING_LIMIT` superior em um par em que você vê um potencial específico. O exemplo a seguir faz exatamente isso.

```
"BTC-ADA": {
	"strategy": "stepgain",
	"enabled": true,
	"override": {
                "TRADING_LIMIT": 9,
                 }
```

## Nomeação de estratégia

Você pode criar diferentes variantes da mesma estratégia e atribuir um nome a elas.

Por exemplo, você pode salvar uma segunda estratégia de etapas com um nome diferente. Basta verificar se os parâmetros `BUY_METHOD` e `SELL_METHOD` correspondem a uma das estratégias disponíveis listadas na parte superior desta página.

```
"Bullish-stepgain": {
	"BUY_METHOD": "stepgain",
	"SELL_METHOD": "stepgain",
	...
	}
```
A sintaxe do par para usar essa estratégia seria semelhante a:

```
"BTC-ADA": {
	"strategy": "Bullish-stepgain",
	"enabled": true,
	"override": {  },
	}
```
