**Model** `/root/app/example/modal/usermodel.class.php`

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
    ?>

**View** `/root/app/example/view/page/cadastrar.phtml`



    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <title>Cadastrar</title>
    </head>
    <body>
      <form action="<?=self::href('user/register')?>">
        <input type="hidden" name="mvc:model" value="User">

        <label>Nome:</label>
        <input type="text" name="name"><br><br>

        <label>E-mail:</label>
        <input type="text" name="email"><br><br>

        <label>Senha:</label>
        <input type="text" name="password"><br><br>
      </form>
    </body>
    </html>

**Controller** `/root/app/example/controller/usercontroller.class.php`

    <?php
    namespace Controller;
    use \Core\Controller;
    use \Model\UserModel;

    class UserController extends Controller {

       public function cadastrar() {
          return $this->load->view('page/cadastrar');
       }

       public function register(UserModel $user = NULL) {
          if (is_null($user))
            return 'Erro...';

          if (empty($user->name))
            return 'Informe um nome...';

          if (empty($user->email))
            return 'Informe um e-mail...';

          if (empty($user->senha))
            return 'Informe uma senha...';

          $user->senha = md5(SALT . $user->senha . SALT);

          $user->active = 1;

          if (self::$connection->save($user))
            return 'Salvo com sucesso.';
          else
            return 'Erro ao tentar salver';
       }
    }