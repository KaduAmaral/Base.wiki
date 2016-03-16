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

#### Extends

O _Controller_ deve estender da classe `\Core\Controller`;

#### Return

O retorno de cada _Action_ será impresso para o usuário.