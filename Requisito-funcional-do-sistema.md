## Requisito funcional do sistema

**RFS 01 - Tela de Boas-Vindas e Cadastro do agendamento:**

O sistema deve exibir uma tela de boas-vindas.
Deve haver um botão "Começar" na tela de boas-vindas.
Ao clicar em "Começar", o sistema deve permitir o cadastro do estabelecimento.
O cadastro do estabelecimento deve incluir o nome obrigatório e o CNPJ (opcional).
O cadastro do estabelecimento também deve incluir o ramo de atividade do estabelecimento.

Na tela inicial mostrar os agendamentos do dia, ordenados pelo horário; Deve ser destacados em cores atendidos/cancelados/atrasados.

Dar prioridade nos agendamentos que não foram atendidos; Será permitido mudar o dia para ver os atendimentos dos dias seguintes;

Exibir o logotipo cadastrado na tela inicial.

**RFS 02 - Agendamento de Serviço:**

O sistema deve permitir o agendamento de serviços.
Para agendar um serviço, o usuário deve fornecer:
Nome do cliente.
CPF do cliente.
Data do agendamento.
Horário do agendamento.
Tipo de serviço a ser realizado.
Deve haver um botão "Agendar Serviço" para confirmar o agendamento.

**RFS 03 - Tela de Agendamentos:**

O sistema deve possuir uma tela de agendamentos.
Na tela de agendamentos, criar uma opção bem destacada para realizar um agendamento: Novo agendamento, com nome, telefone, data e horário. armazenar também os serviços a ser realizados; os serviços favoritos viram antes dos demais serviços e serão ordenados em ordem crescente sendo que pelo menos 1 deve ser escolhido.

Deve haver uma opção para "Visualizar Agendamentos" ao clicar o sistema deve listar todos os agendamentos cadastrados, exibindo informações como nome do cliente, CPF, data, horário e tipo de serviço agendado.

Deve ser possível limpar todos os dados durante a criação do novo agendamento; É preciso fazer a verificação se há outro agendamento no horário escolhido, antes de salvar;

Antes de mudar o agendamento para o atendimento salvo, todos os campos poderão ser alterados.

**RFS 04 - Cadastro de Serviços:**

Descrição: Os usuários devem poder cadastrar serviços que o estabelecimento pode realizar.
Requisito: O sistema deve permitir que os usuários adicionem serviços, especificando um nome, ramo de atividade (opcional), descrição, e a opção de marcá-lo como favorito.

**RFS 05 - Edição de Serviços:**

Descrição: Os usuários devem ser capazes de fazer alterações nos serviços cadastrados.
Requisito: O sistema deve fornecer uma funcionalidade de edição que permita aos usuários atualizar o nome, ramo de atividade, descrição e a marcação como favorito de um serviço existente.

**RFS 06 - Exclusão de Serviços:**

Descrição: Os usuários devem poder excluir serviços cadastrados.
Requisito: O sistema deve permitir que os usuários removam serviços que não desejam mais manter no sistema.

**RFS 07 - Marcação de Serviços como Favoritos:**

Descrição: Os usuários devem ser capazes de marcar serviços como favoritos para fácil acesso posterior.
Requisito: O sistema deve permitir que os usuários marquem ou desmarquem serviços como favoritos, proporcionando um meio de acesso rápido aos serviços favoritos.

**RFS 08 - Descrição do Serviço:**

Descrição: Os usuários devem poder fornecer uma descrição detalhada para cada serviço, que pode ser usada como um helper (assistência ou orientação) no futuro.
Requisito: O sistema deve permitir que os usuários insiram um texto de descrição para cada serviço, que pode conter informações adicionais ou orientações sobre o serviço.

**RFS 09 - Atendimentos:**

O atendimento deverá ser feito a partir de um agendamento; Será possível alterar os serviços agendados como também remover e inserir novos serviços sendo obrigatório ao menos um serviço no atendimento.

Adicionar colaboradores no atendimento será opcional, destacar os colaboradores que possuem afinidades com os serviços.

Ao finalizar o atendimento voltar para a tela inicial e atualizar a lista de atendimentos do dia;

Poderá atualizar o atendimento finalizado mas ele não voltará ser um agendamento.


**RFS 09 - Cadastro de Colaboradores:**

Descrição: O sistema deve permitir o cadastro de colaboradores que podem realizar os serviços oferecidos pelo estabelecimento.
Requisito: O sistema deve coletar informações como nome, informações de contato e outras informações relevantes sobre os colaboradores.

**RFS 10 - Vinculação de Colaboradores a Serviços:**

Descrição: Os colaboradores devem poder ser vinculados aos serviços com os quais têm afinidade.
Requisito: O sistema deve permitir que os colaboradores sejam associados a serviços específicos, indicando sua afinidade com esses serviços.

**RFS 11 - Múltiplos Colaboradores por Serviço:**

Descrição: Vários colaboradores podem ser vinculados a um serviço.
Requisito: O sistema deve suportar a associação de múltiplos colaboradores a um único serviço. Isso permite a flexibilidade na atribuição de tarefas.

**RFS 12 - Pesquisa de Colaboradores por Serviço:**

Descrição: Deve ser possível encontrar colaboradores qualificados para um serviço específico.
Requisito: O sistema deve fornecer uma funcionalidade de pesquisa que permita aos usuários encontrar colaboradores que estejam vinculados a um serviço específico.

**RFS 13 - Afinidade de Colaboradores com Serviços:**

Descrição: A afinidade entre colaboradores e serviços deve ser registrada e usada para otimizar atribuições.
Requisito: O sistema deve permitir que os colaboradores indiquem seu nível de afinidade com cada serviço (por exemplo, em uma escala de 1 a 5), e essa informação deve ser usada para sugerir ou facilitar a atribuição de tarefas.

**RFS 14 - Edição de Informações do Colaborador:**

Descrição: Os colaboradores devem poder atualizar suas informações de contato e afinidades.
Requisito: O sistema deve permitir que os colaboradores editem suas informações pessoais, incluindo nome, informações de contato e níveis de afinidade com os serviços.

**RFS 15 - Remoção de Colaboradores de Serviços:**

Descrição: Os colaboradores devem poder ser removidos dos serviços quando necessário.
Requisito: O sistema deve permitir que os administradores ou colaboradores autorizados desvinculem um colaborador de um serviço específico.

**RFS 16 - Escolha de Tema:**

Descrição: Os usuários devem ter a opção de escolher o tema do aplicativo de acordo com suas preferências.
Requisito: O sistema deve fornecer uma configuração que permita aos usuários escolher entre os seguintes temas: Baseado no sistema operacional, Claro (light) e Escuro (dark).

**RFS 17 - Tema em Todas as Telas:**

Descrição: O tema selecionado deve ser aplicado em todas as telas do aplicativo, não apenas nas telas iniciais.
Requisito: O sistema deve garantir que o tema escolhido pelo usuário seja refletido consistentemente em todas as partes do aplicativo, incluindo menus, páginas de configurações, e conteúdo principal.

