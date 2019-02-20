# Guia de Início Rápido do Gunbot

Este guia descreve os passos essenciais para começar a usar o Gunbot, usando a GUI integrada.

> Se você preferir executar o Gunbot sem a GUI, é necessário editar o arquivo `config.js` com um editor de texto para começar. Este é o único arquivo de configuração do Gunbot que requer qualquer modificação. O arquivo config.js é onde você adiciona suas chaves de exchange, edita suas configurações de bot, estratégias e adiciona pares de negociação. Config.js e a GUI não são mutuamente exclusivos: se você editar suas configurações através da GUI, elas serão detectadas automaticamente e config.js será atualizado de acordo.
>
> [Informações detalhadas sobre todas as opções de configuração](https://github.com/GuntharDeNiro/Gunthy/wiki/Configurando-o-Gunbot_pt)



> **Conteúdo:**
>
> 1. [Baixar Gunbot](#1-baixar-gunbot)
> 2. [Descompactar e instalar](#2-descompactar-e-instalar)
> 3. [Conectar uma exchange](#3-conectar-uma-exchange)
> 4. [Configure uma estratégia de trade](#4-configure-uma-estratégia-de-trade)
> 5. [Adicione Pares](#5-adicione-pares)
> 6. [Iniciando o Gunbot](#6-iniciando-o-gunbot)
> 7. [Fazendo mudanças](#7-fazendo-mudanças)

## 1. Baixar Gunbot
Baixe sua cópia do Gunbot:

Gunbot Standard edition e versões superiores: https://github.com/GuntharDeNiro/BTCT/releases

Gunbot Starter edition: https://github.com/GuntharDeNiro/Gunthy/releases/

 

## 2. Descompactar e instalar
Gunbot tem um processo de instalação fácil: você só precisa descompactar o arquivo zip em uma nova pasta, renomear a pasta e realizar o passo a passo, conforme seu sistema operacional;

Instruções por sistema operacional:
* [[Instalação do Windows|Windows-Instalação_pt]]
* [[Instalação do Macos|MacOS-Instalação_pt]]
* [[Instalação do Linux|Instalação-Linux_pt]]
* [[Instalação do ARM|ARM-Instalação_pt]]

Após a instalação, você pode acessar a GUI abrindo `localhost:5000` em um navegador no mesmo sistema (navegadores modernos recomendados, preferencialmente Chrome ou Firefox).



## 3. Conectar uma exchange

Para poder negociar, você precisa inserir a exchange [[API key | api]] e secret. Para inseri-las na GUI do Gunbot, vá para **Settings > Trading > Exchanges**.

![exchange-keys](https://user-images.githubusercontent.com/2372008/52206416-707ef380-287a-11e9-8f93-881abdbe9e5b.png)

Selecione sua exchange e preencha todos os campos.

- **Master Key:** a chave da API registrada para ser usada com o Gunbot. Essa chave pode ter acesso somente leitura, desde que você use uma chave diferente para negociação real.
- **Master Secret:** O segredo da API para a chave mestra.
- **Key:** A chave de API usada para negociação pode ser a mesma que a Chave Mestra. Essa chave deve existir na mesma conta de troca da chave mestre.
- **Secret:** O segredo da API da chave.
- **Delay:** O fator de atraso (em segundos) para o processamento de pares nesta troca. Configurar isso para 10 deve funcionar em quase todos os casos, você pode abaixá-lo mais tarde para acelerar o processamento de pares depois de verificar se tudo está funcionando.


#### Registre as chaves da API na carteira GUNTHY (opcional)

Gerencie suas próprias chaves de API registrando um endereço de carteira GUNTHY. Após o registro da chave inicial, você poderá atualizar as chaves da API usadas para o Gunbot a qualquer momento, sem nenhum custo.


Leia mais sobre o [[gerenciamento de chaves de API | gerenciamento de chaves de API]].


## 4. Configurar uma estratégia de negociação

Antes de começar a negociar com o Gunbot, você precisará configurar uma estratégia de negociação para designar posteriormente a um par de negociação. Faça isso, vá para **Settings > Strategies > Strategy Configurator**.

![modificar-estratégia](https://user-images.githubusercontent.com/2372008/51757361-724ef700-20c3-11e9-8690-3b957b96a75b.png)

A opção mais fácil, para começar, e aprender como funciona o Gunbot, é com a estratégia [Emotionless](https://github.com/GuntharDeNiro/Gunthy/wiki/Emotionless_pt). Certifique-se de que as [configurações de saldo](https://github.com/GuntharDeNiro/Gunthy/wiki/Emotionless_pt#configurações-de-saldo) refletem a quantidade de moeda base que o Gunbot pode usar para cada pedido de compra e que as taxas de negociação corretas estão definidas.


[[Informações detalhadas sobre as estratégias do Gunbot|Sobre as estratégias do Gunbot_pt]]



## 5. Adicione pares

Adicione um ou mais pares de negociação e atribua a eles a estratégia que você configurou na etapa anterior. Para fazer isso, vá para **Settings > Trading > Trading Pairs**.

![adicionar paras](https://user-images.githubusercontent.com/2372008/51761865-792f3700-20ce-11e9-8a4e-ba331b806136.png)

[[Leia sobre como os pares de negociação funcionam em Gunbot|Configurando-o-Gunbot_pt#pares]]



## 6. Comece a negociar

Para começar a negociar os pares configurados, clique no botão **START BOT CORE** na página **Configurações**.

![start-core](https://user-images.githubusercontent.com/2372008/51761890-8ea46100-20ce-11e9-90ea-4eb69773d510.png)

Para monitorar seu Gunbot, vá para o **Dashboard**. Pode levar um pequeno momento para os dados aparecerem no painel depois de iniciar o núcleo do bot. Atualize o painel depois de alguns segundos, se estiver vazio no início.

Certifique-se de manter o computador que o Gunbot está ligado. Não será possível negociar quando o computador estiver desligado ou no modo de suspensão/hibernação. Você pode fechar o navegador com segurança e o Gunbot continuará sendo executado em segundo plano.



## 7. Fazendo mudanças

Quando você quiser fazer alterações, como adicionar um novo par de negociação, esteja ciente de que as configurações entram em vigor imediatamente.

Se você pretende fazer várias alterações e não desejar que elas entrem em vigor imediatamente, interrompa o núcleo do bot primeiro na página **Settings**.

[[Leia mais sobre como trabalhar com o Gunbot GUI|Usando-a-Gunthy-GUI_pt]]