# O que há de novo no Gunbot v11

Eis uma vista rápida sobre as mudanças mais importantes introduzidas com o Gunbot RT v10


***

### Upgrade

Faça o download da atualização e descompacte-a em uma nova pasta, copie os arquivos config.js e gunbotgui.db da sua instalação anterior da v10 para a nova pasta para manter suas configurações. Caso você tenha usado https para o v10 gui, também certifique-se de copiar os arquivos de chave e certificado para a nova pasta.

Se você tiver pares que já estão em DU ou RT, copie também a pasta / json da v10 para a v11.

Novos parâmetros de estratégia para v11 serão automaticamente adicionados através da GUI na primeira vez que você atualizar uma estratégia.

Devido às novas bibliotecas usadas, você não pode simplesmente sobrescrever o executável para esta versão.


***

## Novas funções

- **Suporte Huobi:** Gunbot agora suporta negociação na Huobi.
- **Indicadores e gráficos aprimorados:** ajuste dos indicadores para melhor corresponder ao TradingView, os indicadores mostrados na GUI agora correspondem aos dados do indicador com os quais o Gunbot trabalha.
- **Otimização para dispositivos móveis:** a GUI agora é otimizada para uso em dispositivos móveis.
- **Negociação de margem de TV:** a negociação de margem usando o complemento TradingView agora é suportada na Huobi e na Bitfinex.
- **Base múltipla:** o novo `MULTIPLE_BASE` permite negociar a mesma moeda com várias moedas base.
- **Substituir limite de negociação para TV:** especifique o limite de negociação em alertas de compra para substituir sua configuração: BUY_POLONIEX_BTC-ETH_0.01
- **Pare de negociar após um número de ordens de venda:** com `COUNT_SELL` você pode desativar a negociação após um número configurável de ordens de venda de estratégia executadas.
- **Desativar automaticamente a substituição do preço comprado:** agora você pode deixar um `BOUGHT_PRICE` em vigor depois de defini-lo. Ele é desativado automaticamente assim que um preço válido estiver disponível na exchange.
- **Nível de recompra configurável para RT:** com `RT_BUY_UP_LEVEL` você pode especificar quando comprar de volta as unidades de cotação, nas versões anteriores isso era codificado para o ponto de equilíbrio.
- **Ichimoku:** implementado o `DISPLACEMENT`.
- **Cálculo do valor do portfólio aprimorado:** o cálculo do valor do portfólio não depende mais de um serviço de conversão de terceiros.
- **Ordens de venda de limite de parada/pânico como mercado:** onde suportados, pedidos de limite de parada agora são colocados como ordens de mercado para aumentar a probabilidade de preenchê-los o mais rápido possível.
- **Obtenha proteção para todas as estratégias:** agora, todos os métodos de venda podem usar opcionalmente a proteção do ganho.
- **StepGain XTrend:** o uso do XTrend para confirmar pedidos com stepgain é agora opcional, negociação sem essa confirmação é aproximadamente igual ao comportamento herdado de stepgain.
- **Método DCA numérico:** o Double Up agora pode ser usado sem nenhum indicador, trabalhando apenas com mudanças de preço.
- **Nunca compre acima:** apenas permita ordens de compra em uma porcentagem configurável abaixo da última taxa de venda.
- **Novas predefinições de estratégia:** todas as novas instalações agora incluem várias novas predefinições de estratégia.


## Bugfixes

Os problemas mais críticos já foram corrigidos nos releases de correções de bugs para a v10. Novas correções notáveis:

- Tempo de carregamento aprimorados para a GUI nas páginas das folhas de pagamento e gráficos. Mitigando erros de tempo limite durante o carregamento da GUI.
- Permitir que os usuários da Bittrex International usem o Gunbot na nova plataforma.
- Várias correções para KEEP_QUOTE.
- Depreciando o processo de RT separado para a stepgain. O processo normal de RT agora é usado.
- Correção de vários problemas em que os pedidos parcialmente preenchidos atrapalhariam o RT.


------



#### Arquivo
[[Changes in v10|New in 10]]

[[Changes in v9.4.3|New in 943]]

[[Changes in v8.0.3|New in 803]]

[[Changes in v7.0.2|New in 702]]

[[Changes in v7.0.1|New in 701]]

[[Changes in v6.0.2|New in 602]]

[[Changes in v6.0.1|New in 601]]