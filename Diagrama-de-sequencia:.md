## Diagrama de sequencia:

![image](https://github.com/andersonferreirao/projeto-react-native-expo-novo/assets/127803119/a70003e4-4d96-4d4e-a91c-1c6f83386481)


**RFS 01 - Tela de Boas-Vindas**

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

**RFS 02 - Tela de Agendamentos**

Descrição: O sistema deve possuir uma tela de agendamentos. Na tela de agendamentos, criar uma opção bem destacada para realizar um agendamento: Novo agendamento, com nome, telefone, data e horário. Armazenar também os serviços a ser realizados; os serviços favoritos viram antes dos demais serviços e serão ordenados em ordem crescente sendo que pelo menos 1 deve ser escolhido.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de agendamentos.

2. O usuário clica na opção "Novo agendamento".

3. O sistema exibe uma tela para coletar os dados do agendamento.

4. O usuário fornece os dados do agendamento.

5. O sistema valida os dados do agendamento.

6. Se os dados forem válidos, o sistema continua com o agendamento.

7. O sistema exibe uma lista dos serviços cadastrados.

8. O usuário seleciona os serviços a serem realizados.

9. O sistema verifica se pelo menos um serviço foi selecionado.

10. Se nenhum serviço foi selecionado, o sistema exibe uma mensagem de erro.

11. Se pelo menos um serviço foi selecionado, o sistema armazena o agendamento.

12. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de agendamentos

  Sistema -> Usuário: Exibe tela de agendamentos

  Usuário -> Sistema: Clica em "Novo agendamento"

  Sistema -> Usuário: Exibe tela de dados do agendamento

  Usuário -> Sistema: Fornece dados do agendamento

  Sistema -> Sistema: Valida dados do agendamento

  Sistema -> Usuário: Valida dados do agendamento (opcional)

  Usuário -> Sistema: Seleciona serviços a serem realizados

  Sistema -> Sistema: Verifica serviços selecionados

  Sistema -> Usuário: Exibe mensagem de erro (opcional)

  Sistema -> Sistema: Armazena agendamento

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 03 - Cadastro de Serviços** 

Descrição: Os usuários devem poder cadastrar serviços que o estabelecimento pode realizar. Requisito: O sistema deve permitir que os usuários adicionem serviços, especificando um nome, ramo de atividade (opcional), descrição, e a opção de marcá-lo como favorito.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de cadastro de serviços.

2. O usuário fornece os dados do serviço.

3. O sistema valida os dados do serviço.

4. Se os dados forem válidos, o sistema continua com o cadastro.

5. O sistema pergunta se o serviço deve ser marcado como favorito.

6. O usuário fornece uma resposta.

7. O sistema marca o serviço como favorito, se o usuário respondeu "Sim".

8. O sistema cadastra o serviço.

9. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de cadastro de serviços

  Sistema -> Usuário: Exibe tela de cadastro de serviços

  Usuário -> Sistema: Fornece dados do serviço

  Sistema -> Sistema: Valida dados do serviço

  Sistema -> Usuário: Valida dados do serviço (opcional)

  Usuário -> Sistema: Pergunta se serviço deve ser marcado como favorito

  Sistema -> Usuário: Recebe resposta da pergunta

  Sistema -> Sistema: Marca serviço como favorito (se resposta for "Sim")

  Sistema -> Sistema: Cadastra serviço

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 04 - Edição de Serviços**

Descrição: O sistema deve fornecer uma funcionalidade de edição que permita aos usuários atualizar o nome, ramo de atividade, descrição e a marcação como favorito de um serviço existente.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de edição de serviços.

2. O usuário seleciona o serviço a ser editado.

3. O sistema exibe os dados do serviço selecionado.

4. O usuário fornece os novos dados do serviço.

5. O sistema valida os dados do serviço.

6. Se os dados forem válidos, o sistema continua com a edição.

7. O sistema pergunta se o serviço deve ser marcado como favorito.

8. O usuário fornece uma resposta.

9. O sistema marca o serviço como favorito, se o usuário respondeu "Sim".

10. O sistema atualiza o serviço.

11. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de edição de serviços

  Sistema -> Usuário: Exibe tela de edição de serviços

  Usuário -> Sistema: Seleciona serviço a ser editado

  Sistema -> Sistema: Recupera dados do serviço selecionado

  Sistema -> Usuário: Exibe dados do serviço selecionado

  Usuário -> Sistema: Fornece novos dados do serviço

  Sistema -> Sistema: Valida dados do serviço

  Sistema -> Usuário: Valida dados do serviço (opcional)

  Usuário -> Sistema: Pergunta se serviço deve ser marcado como favorito

  Sistema -> Usuário: Recebe resposta da pergunta

  Sistema -> Sistema: Marca serviço como favorito (se resposta for "Sim")

  Sistema -> Sistema: Atualiza serviço

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 05 - Exclusão de Serviços**

Descrição: O sistema deve permitir que os usuários removam serviços que não desejam mais manter no sistema.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de exclusão de serviços.

2. O usuário fornece o nome do serviço a ser excluído.

3. O sistema verifica se o serviço existe.

4. Se o serviço não existir, o sistema exibe uma mensagem de erro.

5. Se o serviço existir, o sistema confirma a exclusão com o usuário.

6. O usuário confirma a exclusão.

7. O sistema exclui o serviço.

8. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de exclusão de serviços

  Sistema -> Usuário: Exibe tela de exclusão de serviços

  Usuário -> Sistema: Fornece nome do serviço a ser excluído

  Sistema -> Sistema: Verifica se serviço existe

  Sistema -> Usuário: Exibe mensagem de erro (se serviço não existir)

  Sistema -> Usuário: Confirma exclusão do serviço

  Usuário -> Sistema: Confirma exclusão

  Sistema -> Sistema: Exclui serviço

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 06 - Marcação de Serviços como Favoritos**

Descrição: O sistema deve permitir que os usuários marquem ou desmarquem serviços como favoritos, proporcionando um meio de acesso rápido aos serviços favoritos.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de serviços.

2. O usuário seleciona o serviço a ser marcado ou desmarcado como favorito.

3. O sistema verifica se o serviço existe.

4. Se o serviço não existir, o sistema exibe uma mensagem de erro.

5. Se o serviço existir, o sistema confirma a marcação ou desmarcação com o usuário.

6. O usuário confirma a marcação ou desmarcação.

7. O sistema atualiza o status do serviço como favorito.

8. O sistema exibe a lista de serviços com o status do serviço atualizado.

Diagrama:


  Usuário -> Sistema: Acessa tela de serviços

  Sistema -> Usuário: Exibe tela de serviços

  Usuário -> Sistema: Seleciona serviço a ser marcado ou desmarcado como favorito

  Sistema -> Sistema: Verifica se serviço existe

  Sistema -> Usuário: Exibe mensagem de erro (se serviço não existir)

  Sistema -> Usuário: Confirma marcação ou desmarcação do serviço

  Usuário -> Sistema: Confirma marcação ou desmarcação

  Sistema -> Sistema: Atualiza status do serviço como favorito

  Sistema -> Usuário: Exibe lista de serviços com status do serviço atualizado

**RFS 07 - Descrição do Serviço**

Descrição: O sistema deve permitir que os usuários insiram um texto de descrição para cada serviço, que pode conter informações adicionais ou orientações sobre o serviço.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de edição de serviços.

2. O usuário seleciona o serviço a ser editado.

3. O sistema exibe os dados do serviço selecionado.

4. O usuário fornece o texto de descrição do serviço.

5. O sistema verifica se a descrição é válida.

6. Se a descrição não for válida, o sistema exibe uma mensagem de erro.

7. Se a descrição for válida, o sistema atualiza a descrição do serviço.

8. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de edição de serviços

  Sistema -> Usuário: Exibe tela de edição de serviços

  Usuário -> Sistema: Seleciona serviço a ser editado

  Sistema -> Sistema: Recupera dados do serviço selecionado

  Sistema -> Usuário: Exibe dados do serviço selecionado

  Usuário -> Sistema: Fornece texto de descrição do serviço

  Sistema -> Sistema: Valida descrição do serviço

  Sistema -> Usuário: Exibe mensagem de erro (se descrição inválida)

  Sistema -> Sistema: Atualiza descrição do serviço

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 08 - Atendimentos**

Descrição: O atendimento deverá ser feito a partir de um agendamento.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de atendimentos.

2. O usuário seleciona o agendamento a ser atendido.

3. O sistema verifica se o agendamento existe.

4. Se o agendamento não existir, o sistema exibe uma mensagem de erro.

5. Se o agendamento existir, o sistema verifica se o usuário é autorizado a iniciar o atendimento.

6. Se o usuário não for autorizado, o sistema exibe uma mensagem de erro.

7. Se o usuário for autorizado, o sistema inicia o atendimento.

8. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de atendimentos

  Sistema -> Usuário: Exibe tela de atendimentos

  Usuário -> Sistema: Seleciona agendamento a ser atendido

  Sistema -> Sistema: Verifica se agendamento existe

  Sistema -> Usuário: Exibe mensagem de erro (se agendamento não existir)

  Sistema -> Sistema: Verifica se usuário é autorizado

  Sistema -> Usuário: Exibe mensagem de erro (se usuário não for autorizado)

  Sistema -> Sistema: Inicia atendimento

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 09 - Cadastro de Colaboradores**

Descrição: O sistema deve permitir o cadastro de colaboradores que podem realizar os serviços oferecidos pelo estabelecimento.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

• Cadastro de Colaborador

1. O usuário acessa a tela de cadastro de colaboradores.

2. O usuário fornece os dados do colaborador.

3. O sistema valida os dados do colaborador.

4. Se os dados forem válidos, o sistema cria o colaborador.

5. O sistema exibe uma mensagem de confirmação.

• Atualização de Colaborador

1. O usuário acessa a tela de atualização de colaboradores.

2. O usuário seleciona o colaborador a ser atualizado.

3. O sistema exibe os dados do colaborador selecionado.

4. O usuário fornece os novos dados do colaborador.

5. O sistema valida os dados do colaborador.

6. Se os dados forem válidos, o sistema atualiza o colaborador.

7. O sistema exibe uma mensagem de confirmação.

• Exclusão de Colaborador

1. O usuário acessa a tela de exclusão de colaboradores.

2. O usuário seleciona o colaborador a ser excluído.

3. O sistema verifica se o colaborador existe.

4. Se o colaborador não existir, o sistema exibe uma mensagem de erro.

5. Se o colaborador existir, o sistema confirma a exclusão com o usuário.

6. O usuário confirma a exclusão.

7. O sistema exclui o colaborador.

8. O sistema exibe uma mensagem de confirmação.

Diagrama:

  === Cadastro de Colaborador ===

  Usuário -> Sistema: Acessa tela de cadastro de colaboradores

  Sistema -> Usuário: Exibe tela de cadastro de colaboradores

  Usuário -> Sistema: Fornece dados do colaborador

  Sistema -> Sistema: Valida dados do colaborador

  Sistema -> Usuário: Exibe mensagem de erro (se dados inválidos)

  Sistema -> Sistema: Cria colaborador

  Sistema -> Usuário: Exibe mensagem de confirmação

  === Atualização de Colaborador ===

  Usuário -> Sistema: Acessa tela de atualização de colaboradores

  Sistema -> Usuário: Exibe tela de atualização de colaboradores

  Usuário -> Sistema: Seleciona colaborador a ser atualizado

  Sistema -> Sistema: Recupera dados do colaborador selecionado

  Sistema -> Usuário: Exibe dados do colaborador selecionado

  Usuário -> Sistema: Fornece novos dados do colaborador

  Sistema -> Sistema: Valida dados do colaborador

  Sistema -> Usuário: Exibe mensagem de erro (se dados inválidos)

  Sistema -> Sistema: Atualiza colaborador

  Sistema -> Usuário: Exibe mensagem de confirmação

  === Exclusão de Colaborador ===

  Usuário -> Sistema: Acessa tela de exclusão de colaboradores

  Sistema -> Usuário: Exibe tela de exclusão de colaboradores

  Usuário -> Sistema: Seleciona colaborador a ser excluído

  Sistema -> Sistema: Verifica se colaborador existe

  Sistema -> Usuário: Exibe mensagem de erro (se colaborador não existir)

  Sistema -> Usuário: Confirma exclusão do colaborador

  Usuário -> Sistema: Confirma exclusão

  Sistema -> Sistema: Exclui colaborador

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 10 - Vinculação de Colaboradores a Serviços**

Descrição: Os colaboradores devem poder ser vinculados aos serviços com os quais têm afinidade.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de vinculação de colaboradores a serviços.

2. O usuário fornece o ID do colaborador e o ID do serviço.

3. O sistema verifica se o colaborador e o serviço existem.

4. Se o colaborador ou o serviço não existirem, o sistema exibe uma mensagem de erro.

5. Se o colaborador e o serviço existirem, o sistema vincula o colaborador ao serviço.

6. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de vinculação de colaboradores a serviços

  Sistema -> Usuário: Exibe tela de vinculação de colaboradores a serviços

  Usuário -> Sistema: Fornece ID do colaborador e ID do serviço

  Sistema -> Sistema: Verifica se colaborador e serviço existem

  Sistema -> Usuário: Exibe mensagem de erro (se colaborador ou serviço não existir)

  Sistema -> Sistema: Vincula colaborador ao serviço

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 11 - Múltiplos Colaboradores por Serviço**

Descrição: Vários colaboradores podem ser vinculados a um serviço.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de vinculação de colaboradores a serviços.

2. O usuário fornece o ID do serviço.

3. O sistema verifica se o serviço existe.

4. Se o serviço não existir, o sistema exibe uma mensagem de erro.

5. Se o serviço existir, o sistema exibe uma lista de colaboradores disponíveis para vinculação.

6. O usuário seleciona os colaboradores a serem vinculados ao serviço.

7. O sistema vincula os colaboradores selecionados ao serviço.

8. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de vinculação de colaboradores a serviços

  Sistema -> Usuário: Exibe tela de vinculação de colaboradores a serviços

  Usuário -> Sistema: Fornece ID do serviço

  Sistema -> Sistema: Verifica se serviço existe

  Sistema -> Usuário: Exibe mensagem de erro (se serviço não existir)

  Sistema -> Usuário: Exibe lista de colaboradores disponíveis para vinculação

  Usuário -> Sistema: Seleciona colaboradores a serem vinculados ao serviço

  Sistema -> Sistema: Vincula colaboradores selecionados ao serviço

  Sistema -> Usuário: Exibe mensagem de confirmação


**RFS 12 - Pesquisa de Colaboradores por Serviço**

Descrição: Deve ser possível encontrar colaboradores qualificados para um serviço específico.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de pesquisa de colaboradores por serviço.

2. O usuário fornece o ID do serviço.

3. O sistema verifica se o serviço existe.

4. Se o serviço não existir, o sistema exibe uma mensagem de erro.

5. Se o serviço existir, o sistema recupera a lista de colaboradores vinculados ao serviço.

6. O sistema exibe a lista de colaboradores vinculados ao serviço, incluindo nome, informações de contato e afinidade com o serviço.

Diagrama:

  Usuário -> Sistema: Acessa tela de pesquisa de colaboradores por serviço

  Sistema -> Usuário: Exibe tela de pesquisa de colaboradores por serviço

  Usuário -> Sistema: Fornece ID do serviço

  Sistema -> Sistema: Verifica se serviço existe

  Sistema -> Usuário: Exibe mensagem de erro (se serviço não existir)

  Sistema -> Sistema: Recupera lista de colaboradores vinculados ao serviço

  Sistema -> Usuário: Exibe lista de colaboradores vinculados ao serviço, incluindo nome, informações de contato e afinidade com o serviço




**RFS 13 - Afinidade de Colaboradores com Serviços**

Descrição: A afinidade entre colaboradores e serviços deve ser registrada e usada para otimizar atribuições.

Participantes:

• Colaborador

• Sistema

Sequência de Eventos:

1. O colaborador acessa a tela de edição de afinidade com serviços.
2. O colaborador fornece o ID do serviço.
3. O sistema verifica se o colaborador tem permissão para editar suas informações pessoais.
4. Se o colaborador não tiver permissão, o sistema exibe uma mensagem de erro.
5. Se o colaborador tiver permissão, o sistema exibe o nível de afinidade atual do colaborador com o serviço.
6. O colaborador fornece o novo nível de afinidade.
7. O sistema atualiza o nível de afinidade do colaborador com o serviço.
8. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Colaborador -> Sistema: Acessa tela de edição de afinidade com serviços

  Sistema -> Colaborador: Exibe tela de edição de afinidade com serviços

  Colaborador -> Sistema: Fornece ID do serviço

  Sistema -> Sistema: Verifica se colaborador tem permissão para editar informações pessoais

  Sistema -> Colaborador: Exibe mensagem de erro (se colaborador não tiver permissão)

  Sistema -> Colaborador: Exibe nível de afinidade atual do colaborador com o serviço

  Colaborador -> Sistema: Fornece novo nível de afinidade

  Sistema -> Sistema: Atualiza nível de afinidade do colaborador com o serviço

  Sistema -> Colaborador: Exibe mensagem de confirmação

**RFS 14 - Edição de Informações do Colaborador**

Descrição: Os colaboradores devem poder atualizar suas informações de contato e afinidades.

Participantes:

• Colaborador

• Sistema

Sequência de Eventos:

1. O colaborador acessa a tela de edição de informações pessoais.
2. O colaborador fornece todas as informações pessoais a serem editadas.
3. O sistema verifica se o colaborador tem permissão para editar suas informações pessoais.
4. Se o colaborador não tiver permissão, o sistema exibe uma mensagem de erro.
5. Se o colaborador tiver permissão, o sistema atualiza as informações pessoais do colaborador.
6. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Colaborador -> Sistema: Acessa tela de edição de informações pessoais

  Sistema -> Colaborador: Exibe tela de edição de informações pessoais

  Colaborador -> Sistema: Fornece todas as informações pessoais a serem editadas

  Sistema -> Sistema: Verifica se colaborador tem permissão para editar informações pessoais

  Sistema -> Colaborador: Exibe mensagem de erro (se colaborador não tiver permissão)

  Sistema -> Sistema: Atualiza informações pessoais do colaborador

  Sistema -> Colaborador: Exibe mensagem de confirmação

**RFS 15 - Remoção de Colaboradores de Serviços**

Descrição: Os colaboradores devem poder ser removidos dos serviços quando necessário.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de remoção de colaboradores de serviços.
2. O usuário fornece o ID do colaborador e o ID do serviço.
3. O sistema verifica se o usuário tem permissão para remover o colaborador do serviço.
4. Se o usuário não tiver permissão, o sistema exibe uma mensagem de erro.
5. Se o usuário tiver permissão, o sistema desvincula o colaborador do serviço.
6. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de remoção de colaboradores de serviços

  Sistema -> Usuário: Exibe tela de remoção de colaboradores de serviços

  Usuário -> Sistema: Fornece ID do colaborador e ID do serviço

  Sistema -> Sistema: Verifica se usuário tem permissão para remover colaborador do serviço

  Sistema -> Usuário: Exibe mensagem de erro (se usuário não tiver permissão)

  Sistema -> Sistema: Desvincula colaborador do serviço

  Sistema -> Usuário: Exibe mensagem de confirmação


**RFS 16 - Escolha de Tema**

Descrição: Os usuários devem ter a opção de escolher o tema do aplicativo de acordo com suas preferências.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de configuração de tema.

2. O usuário seleciona a opção de tema desejada.

3. O sistema salva a opção de tema escolhida pelo usuário.

4. O sistema atualiza o tema do aplicativo para a opção escolhida pelo usuário.

Diagrama:

  Usuário -> Sistema: Acessa tela de configuração de tema

  Sistema -> Usuário: Exibe tela de configuração de tema

  Usuário -> Sistema: Seleciona opção de tema desejada

  Sistema -> Sistema: Salva opção de tema escolhida pelo usuário

  Sistema -> Sistema: Atualiza tema do aplicativo para a opção escolhida pelo usuário


**RFS 17 - Tema em Todas as Telas**

Descrição: O tema selecionado deve ser aplicado em todas as telas do aplicativo, não apenas nas telas iniciais.

Participantes:

• Sistema

• Sequência de Eventos:

1. O usuário seleciona um tema.

2. O sistema salva a opção de tema escolhida pelo usuário.

3. O sistema atualiza o tema do aplicativo para a opção escolhida pelo usuário.

4. O sistema notifica os componentes do aplicativo sobre a alteração de tema.

5. Os componentes do aplicativo atualizam sua aparência de acordo com o novo tema.

Diagrama:

  Sistema -> Sistema: Salva opção de tema escolhida pelo usuário

  Sistema -> Sistema: Atualiza tema do aplicativo para a opção escolhida pelo usuário

  Sistema -> Componentes: Notifica alteração de tema

  Componentes -> Componentes: Atualiza aparência de acordo com o novo tema

**RFS 18 - Texto para Cliente**

Descrição: Para cada atendimento, permitir que o usuário copie um texto genérico com os dados daquele atendimento, para colar em um aplicativo de troca de mensagens, por exemplo.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de detalhes do atendimento.

2. O usuário seleciona a opção "Copiar texto para cliente".

3. O sistema recupera os dados do atendimento.

4. O sistema gera um texto genérico com os dados do atendimento.

5. O sistema copia o texto genérico para a área de transferência do dispositivo.

6. O sistema exibe uma mensagem de confirmação.

Diagrama:

  Usuário -> Sistema: Acessa tela de detalhes do atendimento

  Sistema -> Usuário: Exibe tela de detalhes do atendimento

  Usuário -> Sistema: Seleciona opção "Copiar texto para cliente"

  Sistema -> Sistema: Recupera dados do atendimento

  Sistema -> Sistema: Gera texto genérico com dados do atendimento

  Sistema -> Sistema: Copia texto genérico para área de transferência do dispositivo

  Sistema -> Usuário: Exibe mensagem de confirmação

**RFS 19 - Listagem de Clientes**

Descrição: Na tela de opções, permitir que o usuário possa listar todos os clientes atendidos, exibindo nome e telefone em ordem alfabética.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de opções.

2. O usuário seleciona a opção "Listar clientes".

3. O sistema recupera a lista de clientes atendidos.

4. O sistema ordena a lista de clientes atendidos em ordem alfabética.

5. O sistema exibe a lista de clientes atendidos, incluindo nome e telefone.

Diagrama:

  Usuário -> Sistema: Acessa tela de opções

  Sistema -> Usuário: Exibe tela de opções

  Usuário -> Sistema: Seleciona opção "Listar clientes"

  Sistema -> Sistema: Recupera lista de clientes atendidos

  Sistema -> Sistema: Ordena lista de clientes atendidos em ordem alfabética

  Sistema -> Usuário: Exibe lista de clientes atendidos, incluindo nome e telefone


**RFS 20 - Filtragem de Clientes**

Descrição: Permitir que seja filtrado clientes atendidos em um determinado mês ou ano. Segue exemplo:

Clientes atendidos em agosto/2023;

Clientes atendidos em 2022.

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de listagem de clientes.

2. O usuário seleciona a opção "Filtrar clientes".

3. O sistema exibe uma tela de filtro.

4. O usuário fornece o mês ou ano a ser filtrado.

5. O sistema filtra a lista de clientes atendidos.

6. O sistema exibe a lista de clientes atendidos, filtrada pelo mês ou ano especificado.

Diagrama:

  Usuário -> Sistema: Acessa tela de listagem de clientes

  Sistema -> Usuário: Exibe tela de listagem de clientes

  Usuário -> Sistema: Seleciona opção "Filtrar clientes"

  Sistema -> Usuário: Exibe tela de filtro

  Usuário -> Sistema: Fornece mês ou ano a ser filtrado

  Sistema -> Sistema: Filtra lista de clientes atendidos

  Sistema -> Usuário: Exibe lista de clientes atendidos, filtrada pelo mês ou ano especificado


**RFS 21 - Restauração**

Descrição: Na tela de opções, permitir que o usuário possa voltar o aplicativo às configurações iniciais (ou seja, remover todos os dados de atendimento, agendamento, serviços, empresa, logotipo, tema, etc.).

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de opções.

2. O usuário seleciona a opção "Restaurar".

3. O sistema exibe uma mensagem de confirmação, perguntando ao usuário se ele deseja realmente restaurar o aplicativo.

4. O usuário confirma a restauração.

5. O sistema remove todos os dados do aplicativo.

6. O sistema reinicia o aplicativo.

Diagrama:

  Usuário -> Sistema: Acessa tela de opções

  Sistema -> Usuário: Exibe tela de opções

  Usuário -> Sistema: Seleciona opção "Restaurar"

  Sistema -> Usuário: Exibe mensagem de confirmação

  Usuário -> Sistema: Confirma restauração

  Sistema -> Sistema: Remove todos os dados do aplicativo

  Sistema -> Sistema: Reinicia aplicativo


**RFS 22 - Backup**

Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de opções.

2. O usuário seleciona a opção "Backup".

3. O sistema exibe uma mensagem de confirmação, perguntando ao usuário se ele deseja realmente realizar o backup.

4. O usuário confirma o backup.

5. O sistema gera um arquivo de backup dos dados do aplicativo.

6. O sistema solicita ao usuário um local para armazenar o arquivo de backup.

7. O usuário seleciona um local para armazenar o arquivo de backup.

8. O sistema armazena o arquivo de backup no local selecionado pelo usuário.

Diagrama:

  Usuário -> Sistema: Acessa tela de opções

  Sistema -> Usuário: Exibe tela de opções

  Usuário -> Sistema: Seleciona opção "Backup"

  Sistema -> Usuário: Exibe mensagem de confirmação

  Usuário -> Sistema: Confirma backup

  Sistema -> Sistema: Gera arquivo de backup dos dados do aplicativo

  Sistema -> Usuário: Solicita local para armazenar arquivo de backup

  Usuário -> Sistema: Seleciona local para armazenar arquivo de backup

  Sistema -> Sistema: Armazena arquivo de backup no local selecionado pelo usuário


**RFS 23 - Restauração de Backup**


Participantes:

• Usuário

• Sistema

Sequência de Eventos:

1. O usuário acessa a tela de opções.

2. O usuário seleciona a opção "Restaurar backup".

3. O sistema exibe uma mensagem de confirmação, perguntando ao usuário se ele deseja realmente restaurar o backup.

4. O usuário confirma a restauração.

5. O sistema solicita ao usuário o arquivo de backup a ser restaurado.

6. O usuário seleciona o arquivo de backup a ser restaurado.

7. O sistema restaura os dados do backup.

8. O sistema reinicia o aplicativo.

Diagrama:


  Usuário -> Sistema: Acessa tela de opções

  Sistema -> Usuário: Exibe tela de opções

  Usuário -> Sistema: Seleciona opção "Restaurar backup"

  Sistema -> Usuário: Exibe mensagem de confirmação

  Usuário -> Sistema: Confirma restauração

  Sistema -> Sistema: Solicita arquivo de backup a ser restaurado

  Usuário -> Sistema: Seleciona arquivo de backup a ser restaurado

  Sistema -> Sistema: Restaura dados do backup

  Sistema -> Usuário: Reinicia aplicativo

