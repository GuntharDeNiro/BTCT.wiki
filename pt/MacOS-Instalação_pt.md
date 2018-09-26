# Instalação do Gunbot no Mac OSX

Baixe a versão adequada do seu Gunbot:

Gunbot Standard edition ou superior: https://github.com/GuntharDeNiro/BTCT/releases

Gunbot Starter edition: https://github.com/GuntharDeNiro/Gunthy/releases/

1. Descompacte o arquivo .zip em uma nova pasta. Então, à partir de uma janela de terminal, certifique-se de que Gunbot seja executável:

   `chmod +x gunthy-macos`

2. Comece a executar o Gunbot com o seguinte comando. Mantenha esta janela do terminal aberta.

   `./gunthy-macos`

3. Abra `localhost:5000` em um navegador no mesmo sistema. (navegadores modernos recomendados, de preferência Chrome ou Firefox)

Detalhes

> Dependendo das configurações do sistema, talvez seja necessário adicionar uma regra de firewall para permitir o tráfego de entrada e saída na porta TCP 5000.

Nota para usuários do core: no v10, por padrão, a GUI inicia automaticamente, mas o processamento de pares, não. Para habilitar, defina "start":true no config.js.

Tem problemas? Reinicie seu mac e tente as etapas exatas novamente. Vá para [Solução de problemas](https://github.com/criptonauta/Gunthy/wiki/Solução-de-problemas_pt) se seus problemas persistirem.

> Aviso de segurança: O Gunbot é destinado a ser executado em seu sistema local. Disponibilizar a GUI do Gunbot a partir de redes externas é inerentemente arriscado, apenas o faça por sua própria conta. Esforços consideráveis foram feitos para garantir a GUI, por favor, entendam que conseguir 100% de segurança não é realista.

## Vídeo de Instalação

[Assistir no YouTube](https://youtu.be/ZGDSZbYmWDc)