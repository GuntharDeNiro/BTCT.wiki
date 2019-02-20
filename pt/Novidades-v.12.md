# O que há de novo no Gunbot RT v12

Eis uma vista rápida sobre as mudanças mais importantes introduzidas com o Gunbot v12



***



### Upgrade

Faça o download da atualização e descompacte-a em uma nova pasta, copie os arquivos <code>config.js</code> e <code>gunbotgui.db</code> da sua instalação anterior da v11 para a nova pasta para manter suas configurações. Caso você tenha usado https para o gui, também certifique-se de copiar os arquivos de chave e certificado para a nova pasta.

Se você tiver pares que já estão em DU ou RT, copie também a pasta /json da v11 para a v12.

Novos parâmetros estratégicos para v12 serão automaticamente adicionados através do gui na primeira vez que você atualizar uma estratégia.

* Devido às novas bibliotecas usadas, você não pode simplesmente sobrescrever o executável para esta versão. *


** Faça o download da sua cópia do Gunbot: **

Edição Gunbot Standard e superior: https://github.com/GuntharDeNiro/BTCT/releases

Edição Gunbot Starter: https://github.com/GuntharDeNiro/Gunthy/releases/




***



## Novas funções
- ** Suporte Bitmex: ** Gunbot agora suporta negociação alavancada na Bitmex e Bitmex testnet. A nova função <code>PRE_ORDER</code> permite que você fique à frente do livro de ordens para aumentar a chance de ordens limite. Com o <code>MAKER_FEES</code> todos os trades podem ser colocados como ordens post only, fazendo do Gunbot um market maker!
- ** Estratégias de negociação de margem: ** Estratégias para Bitmex oferecem gatilhos para ir longo, curto, parar e fechar no ROE desejado - ou rastrear ROE!
- ** Verificação de licença na Blockchain **: usando o token GUNTHY, agora é possível autogerenciar suas chaves de API gratuitamente. Leia mais sobre [[Gerenciando chaves de API | gerenciamento de chaves de API]].
- ** ichimoku melhorado: ** Tanto a versão [regular] | Ichimoku] como a versão margem da estratégia ichimoku ficaram muito mais poderosas, agora você pode escolher abrir e fechar trades usando Tenkan- Sen, Kumo ou Kijun-Sen.
- ** Ordens do mercado: ** Opção para usar ordens de mercado em vez de ordens limitadas, personalizável para todos os tipos de pedidos. Trabalha em exchanges que suportam ordens de mercado: Binance, Bitfinex, Bitmex, Coinbase Pro, Kraken e Poloniex.
- ** Exibição de lista no painel da GUI **: Nova exibição de lista para pares no dashboard: todas as informações relevantes em uma rápida visão geral, melhora o tempo de carregamento, especialmente para configurações com muitos pares de negociação.
- ** Melhorias no gráfico **: A GUI agora pode mostrar todos os indicadores suportados pelo Gunbot. Alvos de negociação agora são mostrados em gráficos.
- ** Velas Renko: ** Agora você pode usar velas Renko em vez de velas normais (atualmente só funciona para negociação de margem com ichimoku).
- ** Deprecando <code>CANCEL_ORDERS_CYCLE_CAP</code>, exceto quando estiver usando <code>MAKER_FEES</code> **: os pedidos só serão cancelados automaticamente se o lance/pedido estiver acima/abaixo da taxa do pedido.
- ** Retém o acesso à GUI nos erros de inicialização **: interrompe automaticamente o núcleo do Gunbot quando executado sem pares. Se ocorrerem erros de inicialização, uma notificação de Telegram será enviada e o core será interrompido.
- ** Tema escuro para a página de configurações **: a página de configurações na GUI agora está escura.
- ** Executáveis ​​renomeados **: os principais arquivos executáveis ​​foram renomeados para serem mais coerentes entre os sistemas operacionais.
- ** Várias pequenas alterações **



## Bugfixes

Muitos problemas críticos já foram corrigidos nas versões de correções de bugs da v11. Novas correções notáveis:

- Correção de um problema que não salvaria algumas alterações de configurações feitas na GUI.
- Trabalhe em torno de Binance "minPrice"/"maxPrice" sendo 0.
- Melhor manuseio de PAX e TUSD como moeda base.
- Melhor manuseio de ordens de venda na Binance.
- Correções para SMACROSS, MACD e MACDH que impediram negociações em condições específicas.
- Corrigido retorno de chamada "RSI indefinido".
- Certifique-se de que um par realmente foi vendido antes de deixar <code>COUNT_SELL</code> desativá-lo.
- Corrigir suporte para TUSD como moeda base no Binance.
- Corrigir bibliotecas para suporte ao Raspberry Pi.
- Redução de uso de dados/recursos para a GUI.
- [Solução alternativa](TradingView#to-close-positions-at-bitfinex-use-the-following-alerts) para um problema com o Bitfinex não aceitar encomendas próximas.
- Correção de um problema que redefine a contagem de DU após uma ordem de venda parcial.
- Corrigir um problema com marging trading através de TV add-on em Huobi.
- Várias correções menores.




------



#### Arquivo

[[Changes in v9.4.3|New in 943]]

[[Changes in v8.0.3|New in 803]]

[[Changes in v7.0.2|New in 702]]

[[Changes in v7.0.1|New in 701]]

[[Changes in v6.0.2|New in 602]]

[[Changes in v6.0.1|New in 601]]