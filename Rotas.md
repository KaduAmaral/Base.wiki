## Rotas

No mesmo arquivo `config.php`, dentro da pasta da aplicação, você pode setar as rotas que desejar.

### Exemplo:

```php

use \Core\Routes\Router;

// Registrar Erro 404 - Alias para Router::error(404, [...])
Router::notfound([
   'controller' => 'Error',
   'action' => 'index'
]);

// Registrar Erro 403
Router::error(403,[
   'controller' => 'Error',
   'action' => 'denied'
]);

// Registrar rota: padrão: /
Router::main([
   'controller' => 'Main',
   'action'     => 'index'
]);

// Registrar rota: /index, com base na rota padrão
Router::route('/index', Router::main());

// Registrar rota: /entrar
Router::route('/entrar', [
   'controller' => 'Login',
   'action' => 'index'
]);

// Registrar rota: /post/<Parâmetro Numérico>
Router::route('/post/:id',[
   'controller' => 'Main',
   'action' => 'teste'
])->params([
      'id' => '\d+'
]);

// Registrar rota: /post/<Parâmetro Aplfanumérico>
Router::route('/post/:slug',[
   'controller' => 'Main',
   'action' => 'action'
])->params([
   'slug' => '[a-zA-Z0-9\-_]+'
]);

// Registrar rota: /post/<Data no Formato DD-MM-AAAA>/<Parâmetro Aplfanumérico>
Router::route('/post/:date/:slug', [
   'controller' => 'Main',
   'action' => 'pdate'
])->params([
   'date' => '[0-9]{2}-[0-9]{2}-[0-9]{4}',
   'slug' => '[a-zA-Z0-9\-_]+'
]);
```