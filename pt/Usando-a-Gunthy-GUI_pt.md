# Começando com a Gunthy GUI

Gunbot GUI é uma interface baseada em navegador para Gunbot. Você pode gerenciar completamente as configurações do Gunbot através da GUI, bem como monitorar seus trades e desempenho.

A GUI pode ser acessada a partir do sistema local em que o Gunbot é executado ou de máquinas fora de sua rede local quando o firewall permite tráfego externo.

> Enquanto a GUI permite todo tipo de alteração de configuração, os usuários avançados também podem editar manualmente o config.js e usar a GUI do Gunbot para monitoramento. Cada alteração de configuração feita na GUI é refletida em config.js e vice-versa.

***
> **Conteúdo:**
>
> 1. [Conectar exchanges](#conectar-exchanges)
> 2. [Iniciar e parar o núcleo do bot](#iniciar-e-parar-o-núcleo-do-bot)
> 3. [Configurações do Bot settings](#configurações-do-bot)
> 4. [Configurações do notificador do Telegram](#configurações-do-notificador-do-telegram)
> 5. [Configurações do TradingView add-on](#configurações-do-tradingview-add-on)
> 6. [Configurador de Estratégias](#configurador-de-estratégias)
> 7. [Pares-de-Negociação](#pares-de-negociação)
> 8. [Dashboard](#dashboard)
> 9. [Gráficos](#gráficos)



## Conectar exchanges

Em **Settings > Trading > Exchanges** você pode gerenciar suas conexões com as exchanges. 

![exchanges](https://user-images.githubusercontent.com/2372008/43892707-fac5ac72-9bcc-11e8-8ee7-b563336e6d00.PNG)

Você pode usar o Gunbot para negociar em diferentes exchanges simultaneamente. Os pares de negociação de cada exchange serão processados em paralelo.

Para conectar uma nova exchange, escolha a exchange na lista e preencha os campos.

- **Master Key:** A API que você registrou para ser usada com seu Gunbot. Essa chave pode usar direitos apenas de leitura desde que use outra chave para fazer as negociações.
- **Master Secret:** O API secret da Master Key.
- **Key:** A API key usada para trades. Pode ser a mesma que a Master Key. Essa chave deve existir na mesma conta de exchange que está a Master Key.
- **Secret:** O API secret para a Key.
- **Delay:** O fator de atraso (em segundos) para os pares serem processados na exchange. Deixá-lo em 10 deve funcionar na maioria dos casos; você pode ir abaixando esse valor e após verificar que tudo está ok.

## Iniciar e parar o núcleo do bot

Use o botão **Start bot core** na página **Setting** para iniciar o bot. Alguns segundos após o início, você pode monitorar o bot via Dashboard. 

![start-core](https://user-images.githubusercontent.com/2372008/43893102-2390f444-9bce-11e8-9b76-4d451458022b.PNG)

Enquanto o bot estiver rodando, qualquer mudança de configuração será aplicada imediatamente. 

Como as configurações são aplicadas imediatamente, tenha certeza de parar o bot em certas situações. 

Por exemplo, quando adicionar um novo par com overrides - caso contrário o Gunbot iniciaria aquele par sem os overrides até que essem fossem adicionados.


## Configurações do Bot

Em **Settings > Preferences > Bot Settings** você pode modificar o núcleo do bot. São configurações globais que afetam todos os pares que estiverem rodando.

![bot-settings](https://user-images.githubusercontent.com/2372008/43892730-101d116e-9bcd-11e8-94c2-55ba8ec4e045.PNG)


[[Documentação detalhada para Configurações do Bot|Configuring-Gunbot#bot-settings]]

## Configurações do notificador do Telegram

Gunbot pode enviar notificações via Telegram para cada trade que ocorrer. Para tal, habilite em **Settings > Preferences > Telegram**.

![telegram-settings](https://user-images.githubusercontent.com/2372008/43892785-375dc156-9bcd-11e8-861d-d44883bbbf7e.PNG)

[[Documentação detalhada e instruções para criar um Bot no Telegram|Configuring-Gunbot#telegram-settings-part-of-bot-section]]

## Configurações do TradingView add-on

O TradingView add-on pode ser usado para que o Gunbot execute os alertas de trade que são enviados pelo email do tradingview.com. 

Você precisará conectar o Gunbot ao servidor para que receba os emails do TradingView.

Em **Settings > Preferences > Imap Listener** você pode conectar o seu servidor de email. 

![imap-settings](https://user-images.githubusercontent.com/2372008/43892808-4546d942-9bcd-11e8-943b-7f67a8face3c.PNG)

Assim que o ouvinte IMAP estiver habilitado, o Gunbot processará apenas os alertas do TradingView que chegarem no meail conectado.

[[Documentação detalhada para o Ouvinte IMAP|Configuring-Gunbot#imap-listener-settings-for-tradingview-plugin]]

Para configurar como os alertas são processados, vá em **Settings > Preferences > TradingView**.

![tv-settings](https://user-images.githubusercontent.com/2372008/43892815-4d5c209c-9bcd-11e8-8a4b-fa2027c7ca9b.PNG)

[[Documentação detalhada para o TradingView add-on|TradingView]]

## Configurador de Estratégias

No Gunbot, uma estratégia é uma coleeção de configurações que podem ser designadas para um ou mais pares de negociação. Tais pares seguirão as configurações definidas conforme o informado na estratégia.

Em **Settings > Strategies > Strategy Configurator** você pode ver e modificar as estratégias pré-configuradas ou criar suas próprias.

### Criar uma nova estratégia

![add-strategy](https://user-images.githubusercontent.com/2372008/43892825-5a1a1ee2-9bcd-11e8-9818-319720371902.PNG)

Defina um nome para a estratégia, selecione os métodos de compra e venda. Pressione o botão **Create** para salvar sua nova estratégia.

### Modificar uma estratégia existente

![modify-strategy](https://user-images.githubusercontent.com/2372008/43892831-6046b10e-9bcd-11e8-9f8f-aa48c0d123e4.PNG)

Clique na estratégia e altere seus parâmetros. 

![modify-strategy](https://user-images.githubusercontent.com/2372008/43892885-88b0c5bc-9bcd-11e8-9934-7b20e8108e97.PNG)


Tenha certeza de ter lido sobre as [[Estratégias do Gunbot|Sobre-as-estratégias-do-Gunbot_pt]] antes de começar seus trades. 

Nas páginas de estratégias, você encontrará info detalhada sobre cada método de compra e venda, bem como documentação sobre diferentes parâmetros de cada estratégia.


## Trading pairs

Para configurar quais pares o Gunbot irá negociar, vá para **Settings > Trading > Trading Pairs**.

### Gerenciando trading pairs

![add-pair](https://user-images.githubusercontent.com/2372008/43892851-6f5be43e-9bcd-11e8-911d-eb02e2aff0ed.PNG)


Gunbot usa um formato padronizado para os pares de negociação. Isso permite que você use a mesma sintaxe de pares independente da exchange em que opere. 

O formato é MOEDA_BASE-MOEDA_DE_COTAÇÃO (BASECOIN-QUOTECOIN), onde a moeda base é aquela usada para comprar outro ativo.

[[Mais info sobre nomes de pares em |Configurando-o-Gunbot_pt#pares]]

Para começar a negociar um novo para, insira seu nome, escolha a exchange e pressione o botão **Add**. 

Quando quiser parar temporariamente um par, use o seletor **Enabled**.

### Configurações de Override

Overrides são configurações específicas para um determinado par, que prevalecem sobre as configurações definidas na estratégia que está sendo utilizada.  

![modify-pair](https://user-images.githubusercontent.com/2372008/43892861-79f984a0-9bcd-11e8-81bc-367559ba353d.PNG)

Isso pode ser usado, por exemplo, para usar um `TRADING_LIMIT` em um par específico. 

Quando usar overrides, tenha certeza de inserir os nomes dos parâmetros exatamente como listados nas páginas de [[Estratégias do Gunbot|Sobre-as-estratégias-do-Gunbot_pt]].


## Dashboard

The dashboard (painel) mostra informações sobre todas as contas de exchanges que estão conectadas e possuem pares sendo executados.

![dashboard](https://user-images.githubusercontent.com/2372008/43892900-95263bd8-9bcd-11e8-8723-967fb51e222b.png)

### Portfolio value

The Valor do Portfolio mostra o montante do seu portfolio completo em diferentes moedas-base. Isso inclui moedas que estejam na exchange mesmo que o Gunbot não esteja operando aqueles pares.

### Wallet balances

Em Saldo de Carteiras, você tem uma visão geral de todos os ativos presentes nas contas conectadas.

### Recent trades

Trades Recentes mostram uma lista completa dos últimos trades ocorridos nas exchanges conetadas ao Gunbot. 

### Pair summary

O Resumo de Pares mostra informações relevantes sobre cada par ativo, por exemplo:
- atividade recente
- alvos
- gráfico em tempo real


## Charts

A página de Gráficos mostra uma visão detalhada de cada par ativo, além de incluir muitos dos dados que o Gunbot trabalha 

![charts](https://user-images.githubusercontent.com/2372008/43892916-a3c169b0-9bcd-11e8-878c-8010975df760.png)

Os gráficos, por padrão, estão em tempo real. Assim que você mexer no gráfico, ele não estará mais em tempo real. Clique no ponto amarelo **Realtime** para resetar o gráfico aos seus valores padrão e leitura em tepo real.

### Core checks

As Verificações do Núcleo dão o status de cada par negociado. Por exemplo, é aqui que você vê se um par está realizando o reversal trading.

![core-checks](https://user-images.githubusercontent.com/2372008/43892929-b1273d28-9bcd-11e8-9158-ca505aae5736.PNG)

[[Mais info sobre verificações do núcleo|logs_pt#verificações-de-núcleo]]

### Detalhes de Trailing

Quando qualquer tipo de trailing for usado, é aqui que encontrará as informações relevantes. 

![tssl-info](https://user-images.githubusercontent.com/2372008/43892934-b704c7d8-9bcd-11e8-80bc-adaabe228950.PNG)


Cada tipo de trailing é sempre calculado - essa é a razão que você poderá ver algum dado sobre tipos de trailing que não estejam em uso. 

### Estatísticas de Lucro ou Prejuízo

Na seção **PNL** você encontrará diferentes valores para os pares negociados, em vários timeframes e tipos de trade.

![pnl-stats](https://user-images.githubusercontent.com/2372008/43892954-be6479ce-9bcd-11e8-82f6-656978b38e6a.PNG)

[[Mais detalhes sobre estatísticas de lucro e prejuízo|logs_pt#profitloss]]

### Manual trading

Você pode realizar ordens manuais diretamente através da página de gráficos. 

Gunbot foi projetado levando o trade manual em consideração: quando você compra múltiplas vezes, o Gunbot irá calcular a média do preço de compra e fará seu uso para calcular o ponto de saída; Quando vender manualmente alguma moeda, o Gunbot passará para o modo de compra.

Tenha em mente que configurações para [[cancelamento automático|configurando-o-Gunbot_pt#cancel_orders_enabled]] de ordens também se aplica para ondens manuais.