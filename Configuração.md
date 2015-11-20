## Configuração

Localize o arquivo `/root/app/appsconfig.php` e realize as configurações necessárias para o banco de dados e servidor de e-mails.

__Cada aplicação deve ficar em uma subpasta no diretório `/root/app/`.__

Localize o arquivo `/root/app/appsconfig.php` e configure suas aplicações, de acordo com o exemplo:

    <?php
    return objectify(Array(

       'contoso' => Array(
          'url'          => 'http://contoso.com/',
          'languages'    => ['pt-br', 'en-us', 'es-es'], // Idiomas Disponíveis
          'language'     => 'pt-br',   // Idioma Padrão
          'view'         => APPS . 'example' . DS . 'view' . DS,
          'database'     => Array(
             'drive'  => 'mysql',
             'port'   => 3306,
             'host'   => 'localhost',
             'user'   => 'databaseuser',
             'pass'   => 'databasepassword'
          )
       ),

       'contoso-admin' => Array(
          'url'          => 'http://admin.contoso.com/',
          'languages'    => ['pt-br'], // Idiomas Disponíveis
          'language'     => 'pt-br',   // Idioma Padrão
          'view'         => APPS . 'admin' . DS . 'view' . DS,
          'database'     => Array(
             'drive'  => 'mysql',
             'port'   => 3306,
             'host'   => 'localhost',
             'user'   => 'databaseadmin',
             'pass'   => 'databaseadminpassword'
          )
       )

    ));

E no arquivo `/root/public_html/index.php` defina nas primeiras linhas do arquivo a constante do aplicativo que será executado: 

    <?php
       // Define qual aplicação será executada.
       define('APP', 'example');