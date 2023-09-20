# Documentação Geral

### Resumo do Sistema
### Nome: Aplicativo mobile para gerenciamento de atendimentos e agendamento de serviços prestados KiAgenda.
### Tipo: Aplicação mobile  Linguagem: React Native
### Acesso ao banco de dados: Sim (SQLite)

## KiAgenda

## 1) Introdução:

Este documento tem como objetivo descrever um aplicativo mobile para gerenciamento de atendimentos e agendamentos de serviços prestados, sua implementação e armazenamento no banco de dados pelo SQLite e armazenamento de imagem no File System e o AssyncStorage .
O aplicativo deve permitir que os usuários realizem o gerenciamento dos agendamentos incluindo a descrição dos serviços que serão realizados.

Os dados devem ser armazenados em um banco de dados SQLite e os usuários devem ser capazes de acessar a qualquer momento, mas somente offline.
O sistema deve permitir que os usuários realizem as seguintes ações:
Os usuários receberam uma mensagem de boas vindas, será exibido também um wizard com as principais funcionalidades do aplicativo sendo permitido que os usuários possam pular essa etapa. 
Permitir que os usuários realizem o cadastro com os dados iniciais sendo que esses dados serão informados na primeira inicialização do aplicativo 
Os usuários deverão informar o nome do estabelecimento que é obrigatório sendo CNPJ, logotipo e ramo da atividade são opcionais.
O ramo de atividade será obrigatório no caso de atividades pré-cadastradas podendo haver atividades comuns favoritas entre diferentes ramos;
Após o preenchimento dos dados iniciais, o aplicativo irá exibir a tela inicial.

 * Verificando a Primeira Inicialização:
Ao ser iniciado, o aplicativo verifica se é a primeira vez que está sendo executado no dispositivo. Isso é feito por meio de um registro interno que indica se a inicialização já ocorreu anteriormente.

* Mensagem de Boas-Vindas
Se for identificado que esta é a primeira inicialização, o aplicativo apresentará uma mensagem amigável de boas-vindas ao usuário.

* Apresentação das Principais Funcionalidades
Após a mensagem de boas-vindas, o aplicativo exibirá uma rápida apresentação das principais funcionalidades por meio de um assistente wizard. Essa etapa tem o objetivo de orientar o usuário sobre como utilizar o aplicativo.
O usuário terá a opção de pular esta etapa se desejar.

* Cadastro de Dados Iniciais
Após a apresentação das principais funcionalidades, o aplicativo solicitará ao usuário que forneça alguns dados iniciais para configurar o aplicativo de acordo com as necessidades dele. Os dados a serem informados são os seguintes:

* Nome do Estabelecimento (Obrigatório)
O usuário deve informar o nome do estabelecimento ao qual o aplicativo está sendo associado. Este campo é obrigatório.

* CNPJ (Opcional)
O CNPJ do estabelecimento pode ser fornecido, mas não é obrigatório. Caso o usuário escolha não fornecer o CNPJ, o aplicativo continuará normalmente com as configurações padrão

* Logotipo
O usuário pode carregar o logotipo do estabelecimento, mas isso é opcional. Se o logotipo não for fornecido, o aplicativo utilizará o logotipo padrão.

* Ramo de Atividade (Opcional)
O usuário pode especificar o ramo de atividade do estabelecimento, mas isso também é opcional. O campo de ramo de atividade pode ser preenchido com informações como "geral", "escritório contábil", "advocacia", "salão de beleza", "oficina mecânica", etc.

* Atividades Comuns Favoritas
O aplicativo permite que o usuário marque atividades comuns como favoritas para facilitar o acesso rápido a elas. O usuário pode adicionar atividades comuns favoritas após preencher os dados iniciais.

* Tela Inicial
Após preencher os dados iniciais, o aplicativo exibirá a tela inicial. O conteúdo específico dessa tela será desenvolvido em um próximo incremento.

* Configurações do Aplicativo
A partir da tela inicial, o usuário pode acessar as configurações do aplicativo. As opções de configuração incluem:

* Alteração de Nome do Estabelecimento
O usuário pode alterar o nome do estabelecimento associado ao aplicativo.

* Alteração/Remoção de CNPJ
O usuário pode alterar ou remover o CNPJ do estabelecimento.

* Alteração/Remoção de Logotipo
O usuário pode alterar ou remover o logotipo do estabelecimento.

* Importação de Atividades Comuns de Outros Ramos de Atividade
O usuário tem a opção de importar atividades comuns de outros ramos de atividade para enriquecer as opções disponíveis no aplicativo.
Isso conclui a documentação da funcionalidade de primeira inicialização do aplicativo, conforme as especificações fornecidas. Certifique-se de testar essa funcionalidade para garantir que tudo funcione conforme o esperado.

## 2) Arquitetura do sistema:
O sistema desenvolvido utiliza o padrão Model View Controller (MVC) para organizar suas estruturas internas. São utilizadas três camadas:  

**Aplicação (View):**
Camada responsável pela interface com o usuário. Desenvolvida na linguagem React.

**Controle (Controller):** 
Camada responsável pela comunicação entre a camada de aplicação e o banco de dados. Nessa camada são implementadas as regras de negócio do sistema, bem como as validações dos dados. 

**Modelo (Model):**
Camada que possui classes representando as tabelas existentes no banco de dados. 

## 3) Tecnologias utilizadas:
**React** é um framework JavaScript criado pelo Facebook (atual Meta) que é usado para criar interfaces de usuário (UI) em aplicativos web. Ele é popular por ser fácil de usar, altamente flexível e escalável, e é usado por muitas empresas de tecnologia, incluindo o Facebook, Instagram e Airbnb.

O **AssyncStorage** é uma API nativa do React Native, utilizada para armazenar dados persistentes no dispositivo. É uma forma de salvar dados no formato chave e valor os dados salvos com a API AsyncStorage, são assíncronos, com isso retornam um Promisse, e em caso de erro retorna um Error. A utilidade do AsyncStorage se torna indispensável quando precisamos armazenar dados em nosso dispositivo de forma definitiva e não temporária, um exemplo disso, quando temos uma página de login e gostaríamos de guardar o login ou id do usuário para que o mesmo seja exibido sem a necessidade do usuário informar esse login ao retornar para a app.

O **SQLite** é um banco de dados relacional que, diferentemente de outras ferramentas do tipo, não armazena informações em um servidor. Essa independência acontece porque ele consegue colocar os seus arquivos dentro de si próprio. Essa base de dados é de código aberto e gratuita, sendo muito utilizada em aplicações mobile, com foco no sistema Android.

O **File System** é um conjunto de regras e estruturas usadas para organizar, gerenciar e armazenar informações em HDDs, módulos SSDs, CDs, DVDs, pen drives e cartões de memória.

## 5) Requisito não funcional de usuário

RNF 01 - Utilização do sistema deve ser executado a partir do celular do cliente.

## 6) Requisito funcional de usuário

RF01 - Na tela de boas vindas clicar em começar e realizar o cadastro do estabelecimento;

RF02 - Realizar o cadastro informando o nome e o CNPJ (opcional) e o ramo de atividade;

RF03 - Agendar o serviço informando o nome do cliente, CPF, data, horário e o tipo de serviço a ser realizado e selecionar agendar serviço;

RF04 - Na tela de agendamentos clique em visualizar agendamentos para listar todos os agendamentos cadastrados;

## 7) Requisito não funcional do sistema

RNF01 – Utilização como o cliente utiliza o sistema do seu celular seja Android ou IOS, o sistema proposto foi desenvolvido utilizando a linguagem de programação React Native e foi utilizado AsyncStorage dessa forma será feito o armazenamento dos dados do sistema;

**Desempenho:**

Descrição: O sistema deve ser responsivo e garantir tempos de resposta aceitáveis, mesmo quando houver um grande número de colaboradores, serviços e usuários. O tempo de carregamento das páginas e a capacidade de resposta do aplicativo devem ser otimizados.

**Segurança:**

Descrição: O sistema deve garantir a segurança dos dados do usuário, incluindo informações pessoais e preferências de tema. A autenticação e autorização devem ser implementadas de forma robusta, e as comunicações devem ser criptografadas.

**Usabilidade:**

Descrição: O sistema deve ser intuitivo e fácil de usar, independentemente do tema escolhido. A mudança de tema não deve afetar negativamente a usabilidade. A interface do usuário deve ser acessível para todos os usuários, incluindo aqueles com deficiências.

**Confiabilidade:**

Descrição: O sistema deve ser altamente confiável, minimizando falhas e interrupções. Deve ser capaz de lidar com situações de erro de forma elegante, minimizando a perda de dados e a interrupção do serviço.

**Manutenção:**

Descrição: O sistema deve ser bem documentado e modular, facilitando a manutenção contínua e a implementação de atualizações. As atualizações de tema e funcionalidades devem ser aplicadas de forma transparente e sem interrupção do serviço.

**Compatibilidade:**

Descrição: O sistema deve ser compatível com uma variedade de dispositivos, navegadores e sistemas operacionais. As mudanças de tema devem ser testadas em diferentes plataformas para garantir a consistência visual.

**Escalabilidade:**

Descrição: O sistema deve ser escalável para acomodar um aumento no número de colaboradores, serviços e usuários. A capacidade de lidar com picos de tráfego e carga de trabalho deve ser planejada.

**Disponibilidade:**

Descrição: O sistema deve estar disponível para uso a maior parte do tempo, com um tempo de inatividade planejado mínimo para manutenção. Deve atender a um acordo de nível de serviço (SLA) especificado.

**Interoperabilidade:**

Descrição: O sistema deve ser projetado para interagir de forma eficaz com outros sistemas, APIs e serviços externos, permitindo a troca de dados e integrações sem problemas.

**Legal e Regulamentar:**

Descrição: O sistema deve cumprir todas as leis e regulamentos relevantes relacionados à proteção de dados, privacidade do usuário e outras regulamentações aplicáveis.

**Sustentabilidade:**

Descrição: O sistema deve ser desenvolvido com considerações sustentáveis, como otimização de consumo de energia e minimização de recursos computacionais sempre que possível.

## 8) Requisito funcional do sistema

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


## 9) Diagrama de casos de uso:

![Diagrama de casos de uso](https://github.com/andersonferreirao/projeto-react-native-expo-novo/assets/127803119/c86a5a39-e669-42f6-a819-7658f86331fc)

## 10) Diagrama de sequencia:

## 11) Diagrama de classe:

```mermaid
classDiagram
    class Cadastro{
      +nomeEstabelecimento
      +cnpj
      +ramoAtividade
      +servicos

      handleFinalizarCadastro ()
    }
    class BoasVindas{
      +nomeEstabelecimentoCadastrado
      +cnpjCadastrado

      checkCadastro ()
      handleEditarClick ()
      handleOkClick ()
    }
    class EditarCadastro{
      +nomeEstabelecimento
      +cnpj

      handleSalvarCadastro ()
    }
    class App{
        +Stack
    }

```

