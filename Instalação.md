A instalação da aplicação é simples. Porém, é alguns requisitos é necessário para a que a instalação seja concluída com sucesso. Para isso, é necessário instalar alguns módulos para emular a aplicação local.

* PHP
* MySQL

Aqui na equipe EMAG2, utilizamos o **WAMP server**, e você pode fazer o download [neste link](http://www.wampserver.com/en/). Não será nossa responsábilidade ensinar como instalar essa aplicação.

Agora com o servidor de aplicação configurado em sua máquina, vamos instalar a plataforma. Vamos seguir os passos abaixo:

1. Crie um diretório com o nome **emag2** integrado ao diretório de emulação do ser servidor. Ex: _www_ ou _htdocs_.
2. Agora, vamos ao banco de dados MySQL para criar uma nova base de dados. Defina o nome também como **emag2**. Você pode usar o _localhost/phpmyadmin_ para criar a base de dados.
3. Com a base de dados criada, precisamos apontar em nosso arquivo de configuração do projeto, o [config.php](https://github.com/codenome/EMAG2/blob/master/config.php). Esse arquivo contém uma configuração direciona a plataforma para algum banco de dados: o de produção ou o de desenvolvimento. Por padrão está o de desenvolvimento. Mas esse padrão pode ser mudado caso queira a aplicação para uma base de dados de produção. Para isso, basta ir no arquivo [environment.php](https://github.com/codenome/EMAG2/blob/master/environment.php) e mudar a global de _development_ para _production_.
4. Agora, acesse em seu navegador o endereço localhost/emag2.

