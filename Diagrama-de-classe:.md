## Diagrama de classe:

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