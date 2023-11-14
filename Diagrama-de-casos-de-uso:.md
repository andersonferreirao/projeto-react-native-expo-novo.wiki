## Diagrama de casos de uso:

![Incremento 4](https://github.com/andersonferreirao/projeto-react-native-expo-novo/assets/127803119/dd74d198-47e0-461f-9bc7-dc3c08aebebf)


**Nome do Caso de Uso: Cadastrar Estabelecimento**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que o usuário cadastre as informações essenciais de um estabelecimento no sistema, como o nome do estabelecimento e, opcionalmente, o CNPJ (Cadastro Nacional da Pessoa Jurídica). Além disso, o usuário deve fornecer informações sobre o ramo de atividade do estabelecimento.

**Fluxo Básico:**

O caso de uso começa quando o usuário decide cadastrar um estabelecimento no sistema.

O sistema exibe um formulário de cadastro de estabelecimento, que inclui os seguintes campos obrigatórios:

Nome do Estabelecimento: O nome do estabelecimento é inserido pelo usuário.
CNPJ (Opcional): Caso o estabelecimento tenha um CNPJ, o usuário pode inseri-lo. Essa informação é opcional, mas pode ser útil para fins de identificação.
Ramo de Atividade: O usuário seleciona o ramo de atividade do estabelecimento a partir de uma lista de opções ou insere essa informação.
O usuário preenche os campos necessários no formulário de cadastro.

O usuário confirma o cadastro clicando em um botão "Cadastrar Estabelecimento".

O sistema valida os dados inseridos para garantir que todos os campos obrigatórios estejam preenchidos corretamente.

Após a validação bem-sucedida, o sistema registra as informações do estabelecimento no banco de dados.

O sistema exibe uma mensagem de confirmação informando que o estabelecimento foi cadastrado com sucesso.

**Nome do Caso de Uso: Agendar Serviço**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que um usuário agende um serviço específico em um estabelecimento. O agendamento inclui informações como o nome do cliente, CPF, data e horário desejados para o serviço, bem como o tipo de serviço a ser realizado.

**Fluxo Básico:**

O caso de uso começa quando o usuário decide agendar um serviço em um estabelecimento.

O usuário seleciona o estabelecimento onde deseja agendar o serviço.

O sistema exibe um formulário de agendamento de serviço, que inclui os seguintes campos obrigatórios:

*Nome do Cliente: O cliente insere seu nome.

*CPF do Cliente: O cliente insere seu CPF para identificação.

*Data do Agendamento: O cliente seleciona a data desejada para o agendamento.

*Horário do Agendamento: O cliente seleciona o horário desejado para o serviço.

*Tipo de Serviço: O cliente escolhe o tipo de serviço a ser realizado a partir de uma lista de opções.

O usuário preenche os campos necessários no formulário de agendamento.

O usuário confirma o agendamento clicando em um botão "Agendar Serviço".

O sistema valida os dados inseridos para garantir que todos os campos obrigatórios estejam preenchidos corretamente e que a data e hora escolhidas estejam disponíveis.

Após a validação bem-sucedida, o sistema registra o agendamento no banco de dados, associando-o ao cliente e ao estabelecimento.

**Nome do Caso de Uso: Visualizar Agendamentos**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que um colaborador ou administrador acesse uma lista de todos os agendamentos registrados em um estabelecimento, exibindo informações como nome do cliente, CPF, data, horário e tipo de serviço agendado.

**Fluxo Básico:**

O caso de uso começa quando um colaborador decide visualizar a lista de agendamentos em um estabelecimento.

O usuário faz login no sistema com as devidas permissões para acessar as informações de agendamentos.

O sistema recupera os registros de agendamentos do banco de dados relacionados ao estabelecimento.

O sistema exibe uma lista de agendamentos, onde cada entrada contém informações como:

*Nome do Cliente: Nome do cliente que agendou o serviço.

*CPF do Cliente: Identificação do cliente.

*Data do Agendamento: Data em que o serviço foi agendado.

*Horário do Agendamento: Hora do dia em que o serviço está programado.

*Tipo de Serviço: Descrição do serviço agendado.

**Nome do Caso de Uso: Adicionar, editar e excluir Serviço**

**Ator Principal: Usuário**

**Resumo :** Este caso de uso permite que o administrador ou funcionário do estabelecimento adicione,edite e exlua um serviço ao sistema.

**Fluxo Básico:**

**Adicionar**

Um usuário decide adicionar um novo serviço ao sistema. Para fazer isso, eles preenchem um formulário de cadastro que inclui os seguintes campos: Nome do Serviço, Ramo de Atividade (opcional), Descrição e a opção de Marcar como Favorito (opcional).

**Editar**

Um usuário decide editar um serviço existente no sistema. O processo envolve os seguintes passos:

O usuário inicia o processo de edição do serviço.

O sistema exibe a lista de serviços disponíveis para edição.

O usuário seleciona o serviço que deseja editar.

O sistema exibe um formulário de edição pré-preenchido com as informações atuais do serviço.

O usuário realiza as alterações desejadas nos campos de edição, como nome, ramo de atividade, descrição e marcação como favorito.

Após realizar as alterações, o usuário confirma as edições clicando em um botão "Salvar ".

**Excluir**

Um usuário decide excluir um serviço existente no sistema.

O sistema exibe a lista de serviços disponíveis para exclusão.

O usuário seleciona o serviço que deseja excluir.

O sistema solicita confirmação do usuário para a exclusão do serviço.

O usuário confirma a exclusão clicando em um botão "Excluir ".

**Nome do Caso de Uso: Marcar Serviço como Favorito**

**Ator Principal: usuário**

**Resumo**: Este caso de uso permite que um usuário marque um serviço como favorito, tornando-o facilmente acessível para futuros agendamentos ou referência.

**Fluxo Básico:**

O usuário navega para a lista de serviços disponíveis.

O usuário seleciona o serviço que deseja marcar como favorito

**Nome do Caso de Uso: Adicionar, editar e remover Colaborador**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que o usuário adicione, edite e remova um colaborador.

**Adicionar**

O sistema exibe um formulário de cadastro de colaborador, que inclui os seguintes campos:

*Nome do Colaborador: O nome do colaborador é inserido pelo usuário.

O usuário preenche os campos necessários no formulário de cadastro.

**Editar**

O sistema exibe a lista de colaboradores disponíveis para edição.

O usuário seleciona o colaborador que deseja editar.

O sistema exibe um formulário de edição de colaborador, pré-preenchido com as informações atuais do colaborador.

O usuário faz as alterações desejadas nos campos de edição.

**Remover**

O sistema exibe a lista de colaboradores disponíveis para remoção.

O usuário seleciona o colaborador que deseja remover.

O sistema solicita confirmação do usuário para a remoção do colaborador.

**Nome do Caso de Uso: Vincular Colaborador a Serviço**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que o usuário associe um colaborador a um serviço ou tarefa específica, indicando qual colaborador é responsável pela execução desse serviço.

**Fluxo Básico:**

O sistema fornece uma lista de serviços ou tarefas disponíveis que podem ser vinculados a colaboradores.

O usuário seleciona o serviço ou tarefa que deseja vincular a um colaborador.

O sistema exibe uma lista de colaboradores disponíveis.

O usuário seleciona o colaborador que será responsável pela execução desse serviço ou tarefa.

**Nome do Caso de Uso: Afinidade de Colaboradores com Serviços**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que um usuário indique seu nível de afinidade com serviços específicos, classificando-os em uma escala, como de 1 a 5, para expressar sua preferência ou habilidade para executar esses serviços.

**Fluxo Básico:**

O sistema fornece uma lista de serviços disponíveis para os quais o colaborador pode indicar sua afinidade.

O colaborador seleciona um serviço da lista.

O sistema exibe uma escala, onde o colaborador pode classificar sua afinidade com o serviço. Por exemplo, 1 pode representar baixa afinidade, e 5 alta afinidade.

O colaborador atribui uma classificação ao serviço, indicando seu nível de afinidade.

**Nome do Caso de Uso: Escolha da Cor do Tema**

**Ator Principal: Usuário**

**Resumo**: Este caso de uso permite que o usuário selecione a cor do tema do aplicativo entre as opções disponíveis, personalizando a aparência visual do aplicativo de acordo com suas preferências.

**Fluxo Básico:**

O aplicativo vai vir com o tema baseado no Sistema Operacional

O sistema fornece uma lista de opções de cores para o tema do aplicativo,  "Claro (Light)" e "Escuro (Dark)".

O usuário seleciona a opção de cor do tema desejada.

O sistema aplica a cor do tema escolhida em todas as telas do aplicativo, alterando a aparência visual.