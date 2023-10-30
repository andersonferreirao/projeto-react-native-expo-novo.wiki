## Diagrama de casos de uso:

![image](https://github.com/andersonferreirao/projeto-react-native-expo-novo/assets/127803119/8c956b90-2805-4f74-9421-86831746dab2)


**Nome do Caso de Uso: Cadastrar Estabelecimento**

**Ator Principal: Usuário**

Resumo: Este caso de uso permite que o usuário cadastre as informações essenciais de um estabelecimento no sistema, como o nome do estabelecimento e, opcionalmente, o CNPJ (Cadastro Nacional da Pessoa Jurídica). Além disso, o usuário deve fornecer informações sobre o ramo de atividade do estabelecimento.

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

