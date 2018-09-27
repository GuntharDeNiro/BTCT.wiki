# O que há de novo no Gunbot RT v10

Eis uma vista rápida sobre as mudanças mais importantes introduzidas com o Gunbot RT v10



***



### Upgrade

Devido à grande quantidade de alterações entre v9 e v10, recomenda-se fazer uma instalação [[limpa|In%C3%ADcio-R%C3%A1pido_pt]] da v10. Quando você move pares de v9 a v10 que estão em DU ou RT, é recomendável copiar os pares de arquivos json existentes para a pasta /json.

Os caras do [gunbot.tools](https://gunbot.tools) construíram um conversor/validador config.js: você pode usá-lo para converter arquivos v9 config.js para uma configuração v10 válida. Quando você usa a GUI na v9, pode encontrar seu arquivo config.js na pasta /setups.

Nota para usuários principais: a configuração padrão na v10 é que a GUI é iniciada automaticamente, mas o processamento de pares não. Defina "start": true, em config.js para iniciar o processamento de pares.



***



## Novas funções
- **GUI completamente nova:** integrada no executável principal: instalação mais fácil, gerenciamento de configurações mais fácil, gerenciamento de par mais fácil, painel com visão geral do portfólio, gráficos detalhados, negociação manual, 2FA e muito mais!
- ** Ciclagem de pares mais rápida ** a ciclagem ficou mais de 40% mais rápido. Ciclagem paralela para pares de várias exchanges em uma instância do Gunbot.
- **Suporte à KuCoin:** Gunbot agora atua também na KuCoin.
- **Melhorias no [[Reversal trading|Reversal trading]]:** Rework completo sobre como o trade reverso atua em diferentes estratégias, permitindo agora que você acumule após a primeira queda do mercado, seguida de movimentos horizontais. Airdrop foi removido.
- **Novas estratégias:** [[ADX|ADX]], [[ATRTS|ATRTS]], [[Bollinger Bands (TA)|Bollinger Bands TA]], [[EMAspread|EMAspread]], [[Time series analysis|TSA]]. Demais estrategias beta agora são estáveis.
- **Combine livremente qualquer estratégia:** todas as estratégias agora podem ser livremente combinadas na compra e na venda, incluindo Emotionless, Ichimoku e estratégias customizadas.
- **Novos indicadores de confirmação:** ADX, EMASPREAD, StochRSI.
- **Novas opções de saldo:** Opte por um trading limit em porcentagem ou ainda manter uma quantia de moeda cotada quando vender.
- **Validação de cálculos de Lucro/Prejuízo para cada par: estatísticas geral, diário, semanal e mensal estão disponíveis.
- **Habilitar/desabilitar pares:** os pares de trade agora podem ser desabilitados sem que sejam removidos da configuração - eles não irão ciclar até que sejam reabilitados.
- **Melhoria no cálculo do RSI:** ajustes no cálculo de RSI para obter valores mais próximos aos das exchanges e TradingView. O período ajustado para RSI agora é separado so SMAPERIOD.
- **Novos gatilhos para Stochastic e RSI: ambos podem ser usados no modo oscilador ou cruzamento.
- **Kumo sentiments para a Ichimoku:** escolha se os trades com Ichimoku são permitidos para ocorre abaixo ou acima do Kumo.
- **Ajustes no Xtrend:** o trendwatcher para Stepgain foi ajustado para ter menos lag.
- **BOUGHT_PRICE:** você pode deixar um  override BOUGHT_PRICE mesmo quando o ativo já foi vendido - o override só será usado se a exchange não retornar um preço válido.
- **Notificações de teste no Telegram:** após configurar o notificador de trades no Telegram, você pode enviar uma mensagem de teste para confirmar o funcionamento.
- **Confirmação de ordens via Telegram:** opcionalmente, pode confirmar uma ordem de compra e venda antes que o Gunbot a execute.
- **Melhorias no addon do TradingView:** implementando TV_MVTS e uma opção para usar todo o saldo disponível em uma única ordem de compra. Posições de Margem na Poloniex agora podem ser fechadas com um Alerta. Ajustes para melhor lidar com ordens automáticas e manuais.
- **Migração da GDAX para pro.coinbase.com. API keys para GDAX permanecem válidas para o Coinbase Pro. Ordens são postas apenas como post-only.
- **Logs:** cada par agora gera um único arquivo de log que é mais fácil de ler. A função incorporada log-rotate mantém o log em um tamanho mínimo.
- **Wiki:** quase completamente reescrito. Idioma Português também foi adicionado.


## Bugfixes

- Ajustes no cálculo  de P/L nas notificações no Telegram.
- Mitigação do erro "timeout".
- Vários ajustes no addon do TradinView, em particular sobre como lidar com múltiplas ordens com o TradingView add-on.
- Ajustes no comportamento de compra/venda em estratégias customizadas como SMACROSS, EMASPREAD e MACD.
- Locked funds consertado.
- Trailing limits são salvos, assim não se perdem após reinícios do sistema.
- Usando o comprimento máximo em arrays para calcular indicadores caso as exchanges retornem menos velas do que o esperado.



------



#### Arquivo

[[Changes in v9.4.3|New in 943]]

[[Changes in v8.0.3|New in 803]]

[[Changes in v7.0.2|New in 702]]

[[Changes in v7.0.1|New in 701]]

[[Changes in v6.0.2|New in 602]]

[[Changes in v6.0.1|New in 601]]