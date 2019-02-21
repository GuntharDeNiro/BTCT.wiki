# Uso avançado do Gunbot

> Conteúdo:
> 1. [[Executar a GUI em https com um certificado autoassinado|Uso-Avançado_pt#executar-a-gui-em-https-com-um-certificado-autoassinado]]
> 2. [[Executar várias instâncias do Gunbot (incluindo GUI)|Uso-Avançado_pt#executar-várias-instâncias-do-gunbot-incluindo-a-gui]]
> 3. [[Carregar config.js externo|Uso-Avançado_pt#carregar-configjs-externo]]



## Executar a GUI em https com um certificado autoassinado

Para executar a GUI em https, você precisará de um certificado. Abaixo estão instruções para gerar um certificado autoassinado no Windows, Mac e Linux.

Certifique-se de definir o parâmetro `https` em _config.js_ como `true` para ativar o https depois de criar um certificado.

Ao conectar-se à GUI pela primeira vez, você provavelmente encontrará um aviso do navegador devido ao uso de um certificado auto-assinado. Crie uma exceção permanente para não ser avisado novamente no mesmo navegador.

**Windows**

1. Baixe e instale o OpenSSL para windows
2. Vá para a seguinte pasta: C:\OpenSSL-Win64\bin\
3. Clique com o botão direito do mouse em "openssl" e execute como administrador, uma janela cmd é aberta
4. Execute o seguinte comando: `req -newkey rsa: 2048 -nodes -keyout localhost.key -x509 -days 365 -out localhost.crt` (você será solicitado a preencher alguns detalhes, você pode fazer isso ou deixar os campos em branco pressionando enter várias vezes)
5. Copie o localhost.key e localhost.crt de C:\OpenSSL-Win64\bin\ para sua pasta do Gunbot

**Mac**

1. Abra uma janela de terminal e navegue até a sua pasta Gunbot
2. Execute o seguinte comando `openssl req -newkey rsa: 2048 -nodes -keyout localhost.key -x509 -days 365 -out localhost.crt` e certifique-se de inserir o campo de código do país. O resto pode ser deixado em branco

**Linux**

1. Abra uma janela de terminal e navegue até a sua pasta Gunbot. Possivelmente você precisará instalar o openssl através do gerenciador de pacotes primeiro.
2. Execute o seguinte comando `openssl req -newkey rsa: 2048 -nodes -keyout localhost.key -x509 -days 365 -out localhost.crt` e certifique-se de inserir o campo de código do país. O resto pode ser deixado em branco.


## Executar várias instâncias do Gunbot (incluindo a GUI)

Para executar várias instâncias do Gunbot, basta fazer uma cópia de sua pasta para cada instância e certificar-se de que os parâmetros de configurações a seguir sejam exclusivos para cada instância:

* `port` - tanto na seção GUI quanto ws
* `clientport` - na seção ws
* `TOKEN` & `chat_id` na seção bot


## Carregar config.js externo
Você pode carregar o config.js a partir de um URL iniciando o Gunbot manualmente e definir o local externo em um parâmetro extra.

Exemplo:
./gunthy-linx64 config = https://gunthy.org/config.js