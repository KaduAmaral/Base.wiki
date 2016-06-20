## Instalação

Faça o [Download da Base clicando aqui](https://github.com/KaduAmaral/Base/archive/master.zip).

Ou instale com o composer:

    composer create-project kaduamaral/base=<version> <nome do projeto>

Exemplo:

    composer create-project kaduamaral/base=1.0.0-alpha.5.1 meusite

Descompacte os arquivos na pasta do host, a pasta `public_html` é a pasta pública do sistema, onde deve ser colocado os arquivos CSS, JS, Imagens e etc. As _views_ (Conteúdo dinâmico do servidor deve ser colocado dentro da pasta `view` que fica dentro da pasta do seu aplicativo desenvolvido sobre o Base, Ex.: 

    // Exemplo de uma view
    /root/apps/example/view/home.phtml

    // Exemplo de um arquivo CSS
    /root/public_html/css/estilo.css