# Gerenciando chaves de API

Após o registro inicial da licença, você pode gerenciar suas próprias chaves de API e alterá-las a qualquer momento. Com o token GUNTHY, a propriedade da licença é validada na blockchain.



> #### Atenção:
>
> **Você é responsável por suas próprias chaves de API e pela carteira GUNTHY.** Entenda que talvez não possamos ajudá-lo se você perder todas as suas chaves de API e (acessar) seu endereço de carteira. Certifique-se de seguir todos os avisos de segurança ao configurar uma carteira e salvar e fazer o backup da(s) chave(s) de API usada(s) para o Gunbot.

<hr>


> **Conteúdo:**
>
> 1. [Registrando chaves de API em um endereço de carteira GUNTHY](#register-api-keys-to-a-gunthy-wallet-address)
> 2. [Atualizando chaves de API](#update-api-keys)
> 3. [FAQ](#faq)
> 4. [Passos para criar uma carteira GUNTHY](#passos-para-criar-a-gunthy-wallet)



## Registrando chaves de API em um endereço de carteira GUNTHY

Depois que seu revendedor tiver registrado uma [[API key|api]] para ser usada no Gunbot, você poderá assumir o controle e atualizá-lo por conta própria. É assim que funciona:

#### Etapa 1: o Revendedor registra sua chave de API para ser usada com o Gunbot.

Para cada exchange em que você usa o Gunbot, seu revendedor inicialmente registra a chave da API no servidor de licenças do Gunbot.


#### Passo 2. Crie uma carteira GUNTHY.

GUNTHY é um token ERC-20, o que significa que a maioria das carteiras Ethereum são compatíveis.
Use este contrato inteligente para adicionar o token GUNTHY à sua carteira: https://etherscan.io/address/0x3684b581db1f94b721ee0022624329feb16ab653
Endereço do contrato: <code>0x3684b581db1f94b721ee0022624329feb16ab653</code>
Se o software da sua carteira perguntar sobre o número de decimais a ser usado para o GUNTHY, insira 18.
Leia mais sobre os [passos para criar uma carteira GUNTHY](#passos-para-criar-uma-carteira).


#### Etapa 3a. Insira sua(s) chave(s) da API do Exchange

Digite sua(s) chave(s) de exchange em **Settings>Trading>Exchanges**.

No Gunbot, use sua chave de API registrada como chave mestra. Opcionalmente, você pode usar uma chave de API secundária para negociação. Essa chave precisa existir na mesma conta de exchange que a API registrada.

![keys](https://user-images.githubusercontent.com/2372008/52206416-707ef380-287a-11e9-8f93-881abdbe9e5b.png)


#### Etapa 3b. Registre seu endereço de carteira GUNTHY

Digite o endereço da carteira do GUNTHY em **Configurações>Prefences>Gunthy Wallet**.

Digite **seu endereço da carteira do GUNTHY**. Todas as suas chaves de API são registradas nesse endereço da carteira.

Quando você adiciona as chaves registradas ao Gunbot após ter definido seu endereço de carteira, as novas chaves são automaticamente registradas nesta carteira.

![imagem](https://user-images.githubusercontent.com/2372008/52208512-32390280-2881-11e9-96fb-29367a31d618.png)



#### Etapa 4. Receba o lançamento aéreo GUNTHY

Depois de conectar uma exchange, você receberá um airdrop de GUNTHY equivalente ao valor de sua licença por exchange registrada.

Para usar o Gunbot, sua carteira deve conter o valor de GUNTHY para cada exchange em uso.

> Durante o lançamento inicial do novo sistema de licenças, os airdrops ainda não são automáticos. O Gunbot funcionará sem um saldo de tokens até que esse processo seja totalmente testado.


<hr>


## Atualizando chaves de API

Para atualizar sua chave mestra, basta escolher uma exchange conectada e inserir uma nova chave de API.

A chave é então licenciada automaticamente para ser usada em combinação com sua carteira GUNTHY. A nova chave pode ser usada imediatamente e é inserida como Masterkey nas suas configurações de exchange. Caso você use a mesma chave que a chave de negociação, certifique-se de atualizar isso nas configurações das exchanges conectadas.

**O segredo da API é usado apenas para atualizar suas configurações de exchange.**

![imagem](https://user-images.githubusercontent.com/2372008/51823048-6ee38780-22de-11e9-9214-993debf69c5c.png)


<hr>


## Atualizando carteira GUNTHY

Se necessitar de mudar para outra carteira GUNTHY, pode atualizá-la em **Settings > Prefences > Gunthy Wallet**.

Todas as suas chaves de API registradas conectadas ao endereço antigo da carteira serão registradas no novo endereço da carteira após a atualização.


![imagem](https://user-images.githubusercontent.com/2372008/52209089-15053380-2883-11e9-9e71-1476b536210b.png)


<hr>


## PERGUNTAS FREQUENTES


#### Existem custos envolvidos quando atualizo minha chave de API?

Não, quando você gerencia suas próprias chaves de API, não há custos para alterá-las.


#### Com que frequência posso atualizar minha chave de API?

Você pode atualizar suas chaves de API quantas vezes quiser.


#### Posso executar várias instâncias do Gunbot usando a mesma carteira GUNTHY?

Sim.


#### Tenho mais de uma chave de API registrada para a mesma exchange, o que fazer?

Se você tiver várias chaves de API registradas para a mesma exchange, cada chave precisa ser registrada em uma carteira GUNTHY diferente. Você deve executar várias instâncias do Gunbot para fazer isso.


#### Posso alterar minha chave de API para outra exchange?

Não. Você só pode alterar sua chave de API para uma nova chave da mesma exchange.


#### É obrigatório registrar uma carteira GUNTHY para minhas chaves de API?

Este é um novo sistema, atualmente é voluntário registrar uma carteira GUNTHY e gerenciar suas chaves. Esteja ciente de que isso pode mudar no futuro, à medida que o uso do GUNTHY aumenta.


#### Minha licença permite mais chaves API do que eu já registrei, vou perder o airdrop?

Não. Airdrops estão em uma base por chave. Toda vez que você usar uma nova chave registrada no Gunbot e conectá-la à sua carteira do GUNTHY, você receberá tokens para esta nova chave.


#### Não posso simplesmente usar qualquer endereço de carteira?

O abuso não será tolerado. Use somente seu próprio endereço de carteira GUNTHY no Gunbot. Usar seu próprio endereço de carteira é a única maneira de receber e controlar a quantidade necessária de tokens.

<hr>


## Passos para criar uma carteira GUNTHY

Para criar uma carteira GUNTHY, você deve adicionar um token personalizado a uma carteira Ethereum e inserir este endereço de contrato: <code>0x3684b581db1f94b721ee0022624329feb16ab653</code>.

Abaixo você encontrará breves descrições sobre como fazer isso com alguns dos clientes de carteira Ethereum mais usados.

** Se você já tiver uma carteira Ethereum, apenas as etapas para adicionar um contrato personalizado serão aplicadas. **

- [Carteira Ethereum](#ethereum-wallet)
- [MyEtherWallet](#myetherwallet)
- [Metamask](#Metamask)
- [MyCrypto](#MyCrypto)



### Ethereum Wallet

#### Passo 1: crie uma conta

Clique em **Add Account** e siga todos os conselhos de segurança fornecidos.

![imagem](https://user-images.githubusercontent.com/2372008/51180588-eff75380-18c8-11e9-81b5-468596b2026c.png)

#### Etapa 2: adicionar token personalizado

Vá para **Contracts** e clique em **Watch Token** para adicionar um novo token.

![image](https://user-images.githubusercontent.com/2372008/51180761-97748600-18c9-11e9-9f01-8212e6054467.png)

Digite o endereço do contrato do token GUNTHY e confirme.

![image](https://user-images.githubusercontent.com/2372008/51180811-c5f26100-18c9-11e9-80b3-59805a60f43a.png)

#### Etapa 3: copiar endereço

Copie o endereço da conta usando o botão **Copy Address**. Use este endereço no Gunbot.

![imagem](https://user-images.githubusercontent.com/2372008/51181359-406fb080-18cb-11e9-8b5d-9bd307180660.png)

<hr>



### MyEtherWallet

#### Etapa 1: crie uma carteira

Crie uma carteira e siga todas as instruções de segurança.

![image](https://user-images.githubusercontent.com/2372008/51180120-c25dda80-18c7-11e9-8a5c-da0f25c7dac2.png)


#### Etapa 2: adicione um token personalizado

Destravce sua carteira e vá para **Token balances** e clique em **Add Custom Token**. 

Digite o endereço do contrato do token GUNTHY, bem como o símbolo do token (GUNTHY) e o número de decimais (18).

![image](https://user-images.githubusercontent.com/2372008/51180279-529c1f80-18c8-11e9-9372-a65482eeed4c.png)

#### Etapa 3: copie o endereço

Copie o endereço da conta mostrado no topo da página. Use este endereço no Gunbot.

![image](https://user-images.githubusercontent.com/2372008/51180319-73fd0b80-18c8-11e9-8476-99e858267c8b.png)


<hr>


### Metamask


#### Etapa 1: instalar o complemento do navegador e criar uma carteira

Siga as instruções apresentadas para usar a Metamask. Crie uma nova carteira e siga todos os conselhos de segurança fornecidos.

![image](https://user-images.githubusercontent.com/2372008/51181077-6f395700-18ca-11e9-99fe-502e4da0bfc9.png)

#### Etapa 2: Inserir custom token

Clique em **Add Token** par ainserir um novo token. 

![image](https://user-images.githubusercontent.com/2372008/51181206-d22aee00-18ca-11e9-8d87-4dc53c653a42.png)

Digite o endereço do contrato do token GUNTHY e confirme.

![imagem](https://user-images.githubusercontent.com/2372008/51181226-e66eeb00-18ca-11e9-9778-c8ea53419c70.png)

#### Etapa 3: endereço de cópia

Copie o endereço da conta mostrado no lado superior esquerdo da página. Use este endereço no Gunbot.

![imagem](https://user-images.githubusercontent.com/2372008/51181438-72811280-18cb-11e9-9eb4-3794b2d4e84f.png)

<hr>


### MyCrypto

#### Etapa 1: crie uma carteira

Siga o assistente e todos os conselhos de segurança fornecidos.

![imagem](https://user-images.githubusercontent.com/2372008/51181737-3f8b4e80-18cc-11e9-9f92-ff32210a77fa.png)

Crie uma nova carteira e siga todos os conselhos de segurança fornecidos.

![imagem](https://user-images.githubusercontent.com/2372008/51181789-6184d100-18cc-11e9-910b-7e4810d843af.png)

#### Etapa 2: adicionar token personalizado

Vá para **View & Send** e, em seguida, para **Token Balances** para adicionar um token personalizado.

Digite o endereço do contrato do token GUNTHY e confirme.

![imagem](https://user-images.githubusercontent.com/2372008/51182045-30f16700-18cd-11e9-9a33-a6c4b25aee90.png)

#### Etapa 3: endereço de cópia

Copie o endereço da conta mostrado no topo da página. Use este endereço no Gunbot.

![image](https://user-images.githubusercontent.com/2372008/51182092-541c1680-18cd-11e9-97b3-4f70322d5fd8.png)