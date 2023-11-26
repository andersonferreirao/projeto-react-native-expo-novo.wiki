## Diagrama de sequencia:

![image](https://github.com/andersonferreirao/projeto-react-native-expo-novo/assets/127803119/a70003e4-4d96-4d4e-a91c-1c6f83386481)


**Requisito: RFS 01 - Tela de Boas-Vindas**

Descrição: O sistema deve exibir uma tela de boas-vindas com um botão "Começar". Ao clicar em "Começar", o sistema deve permitir o cadastro do estabelecimento. O cadastro do estabelecimento deve incluir o nome obrigatório e o CNPJ (opcional). O cadastro do estabelecimento também deve incluir o ramo de atividade do estabelecimento. Exibir o logotipo cadastrado na tela inicial.

Participantes:

•	Usuário

•	Sistema

Sequência de Eventos:

1.	O sistema exibe a tela de boas-vindas.

2.	O usuário clica no botão "Começar".

3.	O sistema solicita o nome do estabelecimento.

4.	O usuário fornece o nome do estabelecimento.

5.	O sistema valida o nome do estabelecimento.

6.	Se o nome do estabelecimento for válido, o sistema continua com o cadastro.

7.	O sistema solicita o CNPJ do estabelecimento (opcional).

8.	O usuário fornece o CNPJ do estabelecimento (opcional).

9.	O sistema valida o CNPJ do estabelecimento (opcional).

10.	Se o CNPJ do estabelecimento for válido, o sistema continua com o cadastro.

11.	O sistema solicita o ramo de atividade do estabelecimento.

12.	O usuário fornece o ramo de atividade do estabelecimento.

13.	O sistema valida o ramo de atividade do estabelecimento.

14.	Se o ramo de atividade do estabelecimento for válido, o sistema cadastra o estabelecimento.

15.	O sistema salva o logotipo do estabelecimento (se fornecido).

16.	O sistema exibe a tela inicial com o logotipo do estabelecimento.

Diagrama:

  Sistema -> Usuário: Exibe tela de boas-vindas

  Usuário -> Sistema: Clica em "Começar"

  Sistema -> Usuário: Solicita nome do estabelecimento

  Usuário -> Sistema: Fornece nome do estabelecimento

  Sistema -> Sistema: Valida nome do estabelecimento

  Sistema -> Usuário: Valida nome do estabelecimento (opcional)

  Sistema -> Usuário: Solicita CNPJ do estabelecimento (opcional)

  Usuário -> Sistema: Fornece CNPJ do estabelecimento (opcional)

  Sistema -> Sistema: Valida CNPJ do estabelecimento (opcional)

  Sistema -> Usuário: Solicita ramo de atividade do estabelecimento

  Usuário -> Sistema: Fornece ramo de atividade do estabelecimento

  Sistema -> Sistema: Valida ramo de atividade do estabelecimento

  Sistema -> Sistema: Cadastra estabelecimento

  Sistema -> Sistema: Salva logotipo do estabelecimento (se fornecido)

  Sistema -> Usuário: Exibe tela inicial com logotipo do estabelecimento

Observações:

•	O diagrama de sequência mostra a interação entre o usuário e o sistema para exibir a tela de boas-vindas e cadastrar o estabelecimento.

•	O sistema exibe a tela de boas-vindas com um botão "Começar".

•	O usuário clica no botão "Começar" para iniciar o cadastro do estabelecimento.

•	O sistema solicita os dados necessários para o cadastro do estabelecimento.

•	O usuário fornece os dados solicitados.

•	O sistema valida os dados fornecidos pelo usuário.

•	Se os dados forem válidos, o sistema continua com o cadastro.

•	O sistema salva o logotipo do estabelecimento (se fornecido).

•	O sistema exibe a tela inicial com o logotipo do estabelecimento.
