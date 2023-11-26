## Arquitetura do sistema:

O sistema desenvolvido utiliza o padrão Model View Controller (MVC) para organizar suas estruturas internas. Esse padrão é um dos mais populares para desenvolvimento de software, pois permite uma divisão clara das responsabilidades entre as diferentes camadas do sistema.

**Camada de aplicação (View)**

A camada de aplicação é responsável pela interface com o usuário. Ela é responsável por renderizar a tela do sistema e responder às interações do usuário. No caso desse sistema, a camada de aplicação foi desenvolvida na linguagem React, que é uma biblioteca JavaScript para construção de interfaces de usuário.

**Camada de controle (Controller)**

A camada de controle é responsável pela comunicação entre a camada de aplicação e o banco de dados. Ela é responsável por receber as solicitações do usuário da camada de aplicação e executar as operações necessárias no banco de dados. Além disso, a camada de controle também é responsável por implementar as regras de negócio do sistema, bem como as validações dos dados.

**Camada de modelo (Model)**

A camada de modelo é responsável por representar as tabelas existentes no banco de dados. Ela fornece uma interface para acessar os dados do banco de dados. No caso desse sistema, a camada de modelo foi desenvolvida em Java, que é uma linguagem de programação orientada a objetos.