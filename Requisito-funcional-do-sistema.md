## Requisito funcional do sistema

**RFS 01 - Tela de Boas-Vindas e Cadastro do Estabelecimento:**

O sistema deve exibir uma tela de boas-vindas.
Deve haver um botão "Começar" na tela de boas-vindas.
Ao clicar em "Começar", o sistema deve permitir o cadastro do estabelecimento.
O cadastro do estabelecimento deve incluir o nome obrigatório e o CNPJ (opcional).
O cadastro do estabelecimento também deve incluir o ramo de atividade do estabelecimento.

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
Na tela de agendamentos, deve haver uma opção para "Visualizar Agendamentos".
Ao clicar em "Visualizar Agendamentos", o sistema deve listar todos os agendamentos cadastrados, exibindo informações como nome do cliente, CPF, data, horário e tipo de serviço agendado.

**Cadastro de Serviços:**

Descrição: Os usuários devem poder cadastrar serviços que o estabelecimento pode realizar.
Requisito: O sistema deve permitir que os usuários adicionem serviços, especificando um nome, ramo de atividade (opcional), descrição, e a opção de marcá-lo como favorito.

**Edição de Serviços:**

Descrição: Os usuários devem ser capazes de fazer alterações nos serviços cadastrados.
Requisito: O sistema deve fornecer uma funcionalidade de edição que permita aos usuários atualizar o nome, ramo de atividade, descrição e a marcação como favorito de um serviço existente.

**Exclusão de Serviços:**

Descrição: Os usuários devem poder excluir serviços cadastrados.
Requisito: O sistema deve permitir que os usuários removam serviços que não desejam mais manter no sistema.

**Cadastro Independente de Serviços:**

Descrição: Os usuários devem poder criar serviços independentemente do ramo de atividade.
Requisito: O sistema deve permitir que os usuários adicionem serviços sem a necessidade de vinculá-los a um ramo de atividade específico.

**Marcação de Serviços como Favoritos:**

Descrição: Os usuários devem ser capazes de marcar serviços como favoritos para fácil acesso posterior.
Requisito: O sistema deve permitir que os usuários marquem ou desmarquem serviços como favoritos, proporcionando um meio de acesso rápido aos serviços favoritos.

**Descrição do Serviço como Helper:**

Descrição: Os usuários devem poder fornecer uma descrição detalhada para cada serviço, que pode ser usada como um helper (assistência ou orientação) no futuro.
Requisito: O sistema deve permitir que os usuários insiram um texto de descrição para cada serviço, que pode conter informações adicionais ou orientações sobre o serviço.


**Cadastro de Colaboradores:**

Descrição: O sistema deve permitir o cadastro de colaboradores que podem realizar os serviços oferecidos pelo estabelecimento.
Requisito: O sistema deve coletar informações como nome, informações de contato e outras informações relevantes sobre os colaboradores.

**Vinculação de Colaboradores a Serviços:**

Descrição: Os colaboradores devem poder ser vinculados aos serviços com os quais têm afinidade.
Requisito: O sistema deve permitir que os colaboradores sejam associados a serviços específicos, indicando sua afinidade com esses serviços.

**Múltiplos Colaboradores por Serviço:**

Descrição: Vários colaboradores podem ser vinculados a um serviço.
Requisito: O sistema deve suportar a associação de múltiplos colaboradores a um único serviço. Isso permite a flexibilidade na atribuição de tarefas.

**Pesquisa de Colaboradores por Serviço:**

Descrição: Deve ser possível encontrar colaboradores qualificados para um serviço específico.
Requisito: O sistema deve fornecer uma funcionalidade de pesquisa que permita aos usuários encontrar colaboradores que estejam vinculados a um serviço específico.

**Afinidade de Colaboradores com Serviços:**

Descrição: A afinidade entre colaboradores e serviços deve ser registrada e usada para otimizar atribuições.
Requisito: O sistema deve permitir que os colaboradores indiquem seu nível de afinidade com cada serviço (por exemplo, em uma escala de 1 a 5), e essa informação deve ser usada para sugerir ou facilitar a atribuição de tarefas.

**Edição de Informações do Colaborador:**

Descrição: Os colaboradores devem poder atualizar suas informações de contato e afinidades.
Requisito: O sistema deve permitir que os colaboradores editem suas informações pessoais, incluindo nome, informações de contato e níveis de afinidade com os serviços.

**Remoção de Colaboradores de Serviços:**

Descrição: Os colaboradores devem poder ser removidos dos serviços quando necessário.
Requisito: O sistema deve permitir que os administradores ou colaboradores autorizados desvinculem um colaborador de um serviço específico.


**Escolha de Tema:**

Descrição: Os usuários devem ter a opção de escolher o tema do aplicativo de acordo com suas preferências.
Requisito: O sistema deve fornecer uma configuração que permita aos usuários escolher entre os seguintes temas: Baseado no sistema operacional, Claro (light) e Escuro (dark).

**Tema Padrão na Primeira Inicialização:**

Descrição: Na primeira inicialização do aplicativo, o tema deve seguir o padrão do sistema operacional.
Requisito: O sistema deve determinar automaticamente o tema padrão com base nas configurações do sistema operacional do dispositivo e aplicá-lo na primeira vez que o aplicativo for aberto.

**Persistência da Escolha do Tema:**

Descrição: A escolha de tema feita pelo usuário deve ser persistente e lembrada em sessões subsequentes.
Requisito: O sistema deve armazenar a preferência de tema escolhida pelo usuário e aplicá-la em todas as futuras inicializações do aplicativo, a menos que o usuário a altere novamente.

**Tema em Todas as Telas:**

Descrição: O tema selecionado deve ser aplicado em todas as telas do aplicativo, não apenas nas telas iniciais.
Requisito: O sistema deve garantir que o tema escolhido pelo usuário seja refletido consistentemente em todas as partes do aplicativo, incluindo menus, páginas de configurações, e conteúdo principal.

**Alternância de Tema em Tempo Real:**

Descrição: Os usuários devem poder alternar entre os temas em tempo real.
Requisito: O sistema deve fornecer uma opção ou botão que permita aos usuários alterar o tema instantaneamente, sem a necessidade de sair e reiniciar o aplicativo.

**Compatibilidade com Tema Baseado no Sistema Operacional:**

Descrição: O tema "Baseado no sistema operacional" deve ser compatível com as configurações de tema do dispositivo.
Requisito: O sistema deve detectar automaticamente as configurações de tema do sistema operacional e refleti-las no aplicativo sempre que o usuário escolher o tema "Baseado no sistema operacional".