# Documentação Geral

### Resumo do Sistema
### Nome: Aplicativo mobile para gerenciamento de atendimentos e agendamento de serviços prestados KiAgenda.
### Tipo: Aplicação mobile  
### Linguagem: React Native
### Acesso ao banco de dados: Sim (AssyncStorage)

## KiAgenda

## Introdução:

Este documento tem como objetivo descrever um aplicativo mobile para gerenciamento de atendimentos e agendamentos de serviços prestados, sua implementação e armazenamento no banco de dados pelo AssyncStorage e armazenamento de imagem no File System.
O aplicativo deve permitir que os usuários realizem o gerenciamento dos agendamentos incluindo a descrição dos serviços que serão realizados.

Os dados devem ser armazenados em um banco de dados AssyncStorage e os usuários devem ser capazes de acessar a qualquer momento, mas somente offline.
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