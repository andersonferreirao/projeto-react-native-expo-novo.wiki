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
    class Agendamento{
        +String nomeCliente
        +String colaboradores
        +String descricaoServico

        +handleAgendarServico()
        +loadColaboradores()
    }
    class CadastroColaborador{
        +String nomeColaborador
        +int cpfColaborador

        +handleSaveColaborador()
    }
    class EditarAgendamento{
        +String agendamentoEditado
        +String colaboradores

        +handleEditarAgendamento()
    }

    class EditarCadastro{
        +String nomeEstabelecimento
        +int cnpj

        +handleSalvarCadastro()
    }

```