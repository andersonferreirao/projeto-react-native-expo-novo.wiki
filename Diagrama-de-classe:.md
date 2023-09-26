## Diagrama de classe:

```mermaid
classDiagram
    class Cadastro{
      +String nomeEstabelecimento
      +String cnpj
      +String ramoAtividade
      +String servicos

      +handleFinalizarCadastro ()
    }
    class BoasVindas{
      +String nomeEstabelecimentoCadastrado
      +String cnpjCadastrado

      +checkCadastro ()
      +handleEditarClick ()
      +handleOkClick ()
    }
    class EditarCadastro{
      +String nomeEstabelecimento
      +String cnpj

      +handleSalvarCadastro ()
    }
    class App{
        +String Stack
    }

```