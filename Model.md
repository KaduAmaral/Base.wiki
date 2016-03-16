#### Exemplo de Model

    <?php
    namespace Model;
    use \Core\Model;

    class UserModel extends Model {
       public $id;
       public $name;
       public $email;
       public $password;
       public $active;
    }

#### Namespace

Todo _Model_ deve estar no _namespace_ `Model`;

#### Nome do Model

Os _Models_ sempre devem terminar com `Model` no nome, como no exemplo `UserModel`. O arquivo também deve ser salvo com o mesmo nome (tudo em minúsculo, para compatibilidade com o Linux), ex: `usermodel.class.php`;

Se o nome do model (sem o sufixo `Model`) for diferente da tabela no banco de dados, o model deverá receber uma propriedade estática que referencie a tabela:

    private static $_reference = 'users';

#### _Extends_

Um _Model_ sempre deve ser estendido da classe `\Core\Model`;