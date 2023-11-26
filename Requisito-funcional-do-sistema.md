## Requisitos Funcionais do Sistema

**RFS 01 - Tela de Boas-Vindas**

Descrição: 
O sistema deve exibir uma tela de boas-vindas com um botão "Começar". Ao clicar em "Começar", o sistema deve permitir o cadastro do estabelecimento. O cadastro do estabelecimento deve incluir o nome obrigatório e o CNPJ (opcional). 
O cadastro do estabelecimento também deve incluir o ramo de atividade do estabelecimento. 
Exibir o logotipo cadastrado na tela inicial.

Funcionalidade:

•	O sistema deve exibir uma tela de boas-vindas com um botão "Começar".

•	Ao clicar em "Começar", o sistema deve permitir o cadastro do estabelecimento.

•	O cadastro do estabelecimento deve incluir o nome obrigatório e o CNPJ (opcional).

•	O cadastro do estabelecimento também deve incluir o ramo de atividade do estabelecimento.

•	O sistema deve exibir o logotipo cadastrado na tela inicial.

Dados de entrada:

•	Nome do estabelecimento (obrigatório)

•	CNPJ (opcional)

•	Ramo de atividade do estabelecimento

Dados de saída:

•	Estabelecimento cadastrado

•	Logotipo do estabelecimento exibido na tela inicial

Restrições:

•	O nome do estabelecimento deve ser único.

•	O CNPJ deve ser válido.

•	O ramo de atividade do estabelecimento deve ser válido.

Observações: O logotipo do estabelecimento deve ser um arquivo de imagem.

**RFS 02 - Tela de Agendamentos**

Descrição: O sistema deve possuir uma tela de agendamentos. Na tela de agendamentos, criar uma opção bem destacada para realizar um agendamento: Novo agendamento, com nome, telefone, data e horário. Armazenar também os serviços a ser realizados; os serviços favoritos viram antes dos demais serviços e serão ordenados em ordem crescente sendo que pelo menos 1 deve ser escolhido.

Funcionalidade:

•	O sistema deve possuir uma tela de agendamentos.

•	Na tela de agendamentos, deve haver uma opção bem destacada para realizar um agendamento.

•	O agendamento deve incluir o nome do cliente, telefone, data, horário e serviços a serem realizados.

•	Os serviços favoritos devem ser exibidos antes dos demais serviços.

•	Os serviços devem ser ordenados em ordem crescente.

•	Pelo menos 1 serviço deve ser escolhido para o agendamento.

Dados de entrada:

•	Nome do cliente

•	Telefone do cliente

•	Data do agendamento

•	Horário do agendamento

•	Serviços a serem realizados

Dados de saída: Agendamento realizado

Restrições:

•	O nome do cliente deve ser único.

•	O telefone do cliente deve ser válido.

•	A data do agendamento deve ser válida.

•	O horário do agendamento deve ser válido.

•	Os serviços a serem realizados devem ser válidos.

Observações: Os serviços a serem realizados devem ser selecionados de uma lista de serviços cadastrados.

**RFS 03 - Cadastro de Serviços**

Descrição: Os usuários devem poder cadastrar serviços que o estabelecimento pode realizar. 

O sistema deve permitir que os usuários adicionem serviços, especificando um nome, ramo de atividade (opcional), descrição, e a opção de marcá-lo como favorito.

Funcionalidade: 
• O sistema deve permitir que os usuários adicionem serviço.

• Os serviços devem incluir um nome, ramo de atividade (opcional), descrição, e a opção de marcá-lo como favorito.

Dados de entrada:

•	Nome do serviço

•	Ramo de atividade do serviço (opcional)

•	Descrição do serviço

•	Marcação do serviço como favorito

Dados de saída: Serviço cadastrado

Restrições:

•	O nome do serviço deve ser único.

•	O ramo de atividade do serviço deve ser válido.

•	A descrição do serviço deve ser válida.

Observações: O serviço deve ser cadastrado como um registro no banco de dados.

**RFS 04 - Edição de Serviços**

Descrição: O sistema deve fornecer uma funcionalidade de edição que permita aos usuários atualizar o nome, ramo de atividade, descrição e a marcação como favorito de um serviço existente.

Funcionalidade: O sistema deve fornecer uma funcionalidade de edição que permita aos usuários editar os dados de um serviço existente.
A funcionalidade de edição deve permitir que os usuários atualizem os seguintes dados de um serviço existente:

•	Nome

•	Ramo de atividade

•	Descrição

•	Marcação como favorito

Dados de entrada:

•	Nome do serviço

•	Ramo de atividade do serviço (opcional)

•	Descrição do serviço

•	Marcação do serviço como favorito

Dados de saída: Serviço atualizado

Restrições:

•	O nome do serviço deve ser único.

•	O ramo de atividade do serviço deve ser válido.

•	A descrição do serviço deve ser válida.

Observações: O serviço deve ser atualizado como um registro no banco de dados.

**RFS 05 - Exclusão de Serviços**

Descrição: O sistema deve permitir que os usuários removam serviços que não desejam mais manter no sistema.

Funcionalidade: O sistema deve permitir que os usuários excluam serviços existentes.

A exclusão de um serviço deve remover todos os dados relacionados ao serviço, incluindo:

•	Registros no banco de dados

•	Imagens

•	Outros arquivos

Dados de entrada: Nome do serviço

Dados de saída: Serviço excluído

Restrições: O serviço deve existir no sistema.

Observações: A exclusão de um serviço deve ser confirmada com o usuário.

**RFS 06 - Marcação de Serviços como Favoritos**

Descrição: O sistema deve permitir que os usuários marquem ou desmarquem serviços como favoritos, proporcionando um meio de acesso rápido aos serviços favoritos.

Funcionalidade:

•	O sistema deve permitir que os usuários marquem ou desmarquem serviços como favoritos.

•	A marcação ou desmarcação de um serviço como favorito deve ser exibida na lista de serviços.

Dados de entrada: Nome do serviço

Dados de saída: Serviço marcado ou desmarcado como favorito

Restrições: O serviço deve existir no sistema.

Observações: A marcação ou desmarcação de um serviço como favorito deve ser confirmada com o usuário.

**RFS 07 - Descrição do Serviço**

Descrição: O sistema deve permitir que os usuários insiram um texto de descrição para cada serviço, que pode conter informações adicionais ou orientações sobre o serviço.

Funcionalidade:

•	O sistema deve permitir que os usuários insiram um texto de descrição para cada serviço.

•	O texto de descrição deve ser uma string de caracteres.

Dados de entrada: Texto de descrição

Dados de saída: Serviço com a descrição atualizada

Restrições: A descrição não deve ser vazia.

Observações: A descrição deve ser armazenada no banco de dados como uma string de caracteres.

**RFS 08 - Atendimentos**

Descrição: O atendimento deverá ser feito a partir de um agendamento.

Funcionalidade: O atendimento deve ser iniciado a partir de um agendamento existente.

Dados de entrada: ID do agendamento

Dados de saída: Atendimento iniciado

Restrições: O agendamento deve existir no sistema.

Observações: O atendimento deve ser iniciado por um usuário autorizado.

**RFS 09 - Cadastro de Colaboradores**

Descrição: O sistema deve permitir o cadastro de colaboradores que podem realizar os serviços oferecidos pelo estabelecimento.

Funcionalidade: O sistema deve permitir que os usuários criem novos colaboradores, atualizem colaboradores existentes e excluam colaboradores existentes.
Dados de entrada:

•	Nome do colaborador

•	Informações de contato

•	Outras informações relevantes sobre o colaborador

Dados de saída: Colaborador criado, atualizado ou excluído

Restrições: O nome do colaborador deve ser único.

Observações:

•	As informações de contato devem incluir pelo menos um telefone e um e-mail.

•	As outras informações relevantes sobre o colaborador podem ser definidas pelo sistema.

**RFS 10 - Vinculação de Colaboradores a Serviços**

Descrição: Os colaboradores devem poder ser vinculados aos serviços com os quais têm afinidade.

Funcionalidade: O sistema deve permitir que os colaboradores sejam associados a serviços específicos, indicando sua afinidade com esses serviços.


Dados de entrada:

•	ID do colaborador

•	ID do serviço

Dados de saída: Colaborador vinculado ao serviço

Restrições:

•	O colaborador deve existir no sistema.

•	O serviço deve existir no sistema.

Observações: A vinculação pode ser feita por um usuário autorizado.

**RFS 11 - Múltiplos Colaboradores por Serviço**

Descrição: Vários colaboradores podem ser vinculados a um serviço.

Funcionalidade: O sistema deve suportar a associação de múltiplos colaboradores a um único serviço.

Dados de entrada: ID do serviço

Dados de saída: Serviço com os colaboradores vinculados

Restrições: O serviço deve existir no sistema.

Observações: A vinculação pode ser feita por um usuário autorizado.

**RFS 12 - Pesquisa de Colaboradores por Serviço**

Descrição: Deve ser possível encontrar colaboradores qualificados para um serviço específico.

Funcionalidade: O sistema deve fornecer uma funcionalidade de pesquisa que permita aos usuários encontrar colaboradores que estejam vinculados a um serviço específico.

Dados de entrada: ID do serviço

Dados de saída: Lista de colaboradores vinculados ao serviço, incluindo nome, informações de contato e afinidade com o serviço.

Restrições: O usuário deve ser um administrador ou colaborador autorizado.

**RFS 13 - Afinidade de Colaboradores com Serviços**

Descrição: A afinidade entre colaboradores e serviços deve ser registrada e usada para otimizar atribuições.

Funcionalidade: O sistema deve permitir que os colaboradores indiquem seu nível de afinidade com cada serviço (por exemplo, em uma escala de 1 a 5).


Dados de entrada:

•	ID do colaborador

•	ID do serviço

•	Nível de afinidade

Dados de saída: Nível de afinidade do colaborador com o serviço

Restrições: O colaborador deve ter permissão para editar suas informações pessoais.

**RFS 14 - Edição de Informações do Colaborador**

Descrição: Os colaboradores devem poder atualizar suas informações de contato e afinidades.

Funcionalidade: O sistema deve permitir que os colaboradores editem suas informações pessoais, incluindo nome, informações de contato e afinidade com os serviços.

Dados de entrada: Todas as informações pessoais do colaborador, incluindo nome, informações de contato e afinidade com os serviços.

Dados de saída: Informações pessoais atualizadas do colaborador.

Restrições: O colaborador deve ter permissão para editar suas informações pessoais.

**RFS 15 - Remoção de Colaboradores de Serviços**

Descrição: Os colaboradores devem poder ser removidos dos serviços quando necessário.

Funcionalidade: O sistema deve permitir que os administradores ou colaboradores autorizados desvinculem um colaborador de um serviço específico.


Dados de entrada:

•	ID do colaborador

•	ID do serviço

Dados de saída: Colaborador desvinculado do serviço.

Restrições: O usuário deve ser um administrador ou colaborador autorizado.

**RFS 16 - Escolha de Tema**

Descrição: Os usuários devem ter a opção de escolher o tema do aplicativo de acordo com suas preferências.

Funcionalidade: O sistema deve fornecer uma configuração que permita aos usuários escolher entre os seguintes temas: Baseado no sistema operacional, Claro (light) e Escuro (dark).

Dados de entrada: Opção de tema escolhida pelo usuário.

Dados de saída: Tema do aplicativo alterado para a opção escolhida pelo usuário.

Restrições: Nenhuma.

**RFS 17 - Tema em Todas as Telas**

Descrição: O tema selecionado deve ser aplicado em todas as telas do aplicativo, não apenas nas telas iniciais.

Funcionalidade: O sistema deve garantir que o tema escolhido pelo usuário seja refletido consistentemente em todas as partes do aplicativo, incluindo menus, páginas de configurações, e conteúdo principal.

Dados de entrada: Nenhum.

Dados de saída: Tema do aplicativo aplicado em todas as telas.

Restrições: nenhuma

**RFS 18 - Texto para Cliente**

Descrição: Para cada atendimento, permitir que o usuário copie um texto genérico com os dados daquele atendimento, para colar em um aplicativo de troca de mensagens, por exemplo.

Funcionalidade: O sistema deve fornecer uma funcionalidade que permita ao usuário copiar um texto genérico com os dados do atendimento.

Dados de entrada: ID do atendimento

Dados de saída: Texto genérico com os dados do atendimento

Restrições: Nenhuma.

**RFS 19 - Listagem de Clientes**

Descrição: Na tela de opções, permitir que o usuário possa listar todos os clientes atendidos, exibindo nome e telefone em ordem alfabética.

Funcionalidade: O sistema deve fornecer uma funcionalidade que permita ao usuário listar todos os clientes atendidos.

Dados de entrada: Nenhum.

Dados de saída: Lista de clientes atendidos, incluindo nome e telefone em ordem alfabética.

Restrições: Nenhuma.

Observações: A lista de clientes atendidos deve ser atualizada automaticamente, sempre que um novo atendimento for realizado.

**RFS 20 - Filtragem de Clientes**

Descrição: Permitir que seja filtrado clientes atendidos em um determinado mês ou ano. Segue exemplo:

•	Clientes atendidos em agosto/2023;

•	Clientes atendidos em 2022.

Funcionalidade: O sistema deve fornecer uma funcionalidade que permita ao usuário filtrar a lista de clientes atendidos por mês ou ano.

Dados de entrada: Mês ou ano a ser filtrado.

Dados de saída: Lista de clientes atendidos, filtrada pelo mês ou ano especificado.

Restrições: Nenhuma.

**RFS 21 - Restauração**

Descrição: Na tela de opções, permitir que o usuário possa voltar o aplicativo às configurações iniciais (ou seja, remover todos os dados de atendimento, agendamento, serviços, empresa, logotipo, tema, etc.).

Funcionalidade: O sistema deve fornecer uma funcionalidade que permita ao usuário restaurar o aplicativo às configurações iniciais.

Dados de entrada: Nenhum.

Dados de saída: Aplicação restaurada às configurações iniciais.

Restrições: Nenhuma.

Observações: A restauração deve remover todos os dados do aplicativo, incluindo os itens abaixo e deve ser confirmada com o usuário de forma assertiva, informando que todos os dados serão removidos.

•	Atendimentos

•	Agendamentos

•	Serviços

•	Empresa

•	Logotipo

•	Tema

**RFS 22 - Backup**

Descrição: Na tela de opções, permitir que o usuário possa realizar backup do aplicativo, gerando um arquivo que possa ser armazenado no dispositivo.

Funcionalidade: O sistema deve fornecer uma funcionalidade que permita ao usuário realizar backup do aplicativo.

Dados de entrada: Nenhum.

Dados de saída: Arquivo de backup do aplicativo.

Restrições: Nenhuma.

Observações: O backup deve incluir todos os dados do aplicativo, incluindo os itens abaixo e o arquivo de backup deve ser armazenado no dispositivo do usuário em um local de fácil acesso:

•	Atendimentos

•	Agendamentos

•	Serviços

•	Empresa

•	Logotipo

•	Tema

**RFS 23 - Restauração de Backup**

Descrição: Da mesma forma, deve ser possível restaurar um backup realizado anteriormente, ao escolher um arquivo do sistema de armazenamento. Neste caso, os dados atuais devem ser desprezados, e o sistema deve voltar ao estado que estava quando o backup foi realizado.

Funcionalidade: O sistema deve fornecer uma funcionalidade que permita ao usuário restaurar um backup do aplicativo.

Dados de entrada: Arquivo de backup do aplicativo.

Dados de saída: Aplicação restaurada a partir do backup.

Restrições: Nenhuma.

Observações: A restauração deve remover todos os dados atuais do aplicativo, incluindo os itens abaixo e deve ser confirmada com o usuário de forma assertiva, informando que todos os dados serão removidos.

•	Atendimentos

•	Agendamentos

•	Serviços

•	Empresa

•	Logotipo

•	Tema
