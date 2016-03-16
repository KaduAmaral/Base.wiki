#### Exemplo de Controller

    <?php
    namespace Controller;

    use \Core\Controller;

    class MainController extends Controller {
       public function index(){
          return 'Hello World';
       }
    }

#### _Namespace_

Todo _Controller_ deve estar no _namespace_ `Controller`;

#### Nome do _Controller_

Os _Controllers_ sempre devem terminar com `Controller` no nome, como no exemplo `MainController`. O arquivo também deve ser salvo com o mesmo nome (tudo em minúsculo, para compatibilidade com o Linux), ex: `maincontroller.class.php`;

#### _Extends_

O _Controller_ deve estender da classe `\Core\Controller`;

#### Retorno

O retorno de cada _Action_ será impresso para o usuário.