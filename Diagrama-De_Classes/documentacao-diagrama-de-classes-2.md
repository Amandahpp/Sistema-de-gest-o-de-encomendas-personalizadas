# Diagrama de classes — modelo de domínio

![Diagrama de classes](diagrama-de-classes.png)

*Figura 3 — [IMAGEM: exporte do draw.io com este nome]. Atributos com tipos, métodos, multiplicidades e navegabilidade. Losango preenchido: composição; triângulo vazio: generalização.*

## Código Mermaid (para importar no draw.io)

```mermaid
classDiagram
    class Usuario {
        <<abstract>>
        -int id
        -String nome
        -String email
        -String senha
        +fazerLogin() void
        +fazerLogout() void
    }
    class Atendente {
        +cadastrarCliente() void
        +registrarEncomenda() void
    }
    class ResponsavelProducao {
        +consultarEspecificacoes() void
    }
    class Administrador {
        +gerenciarUsuarios() void
        +consultarInfosAdm() void
    }
    class Cliente {
        -int id
        -String nome
        -String telefone
        -String email
        -String endereco
        +cadastrar() void
        +atualizarDados() void
        +consultarEncomendas() void
    }
    class Produto {
        -int id
        -String nome
        -String descricao
        -double precoBase
        -String opcoesPersonalizadas
        +cadastrar() void
        +atualizar() void
    }
    class Encomenda {
        -int id
        -Date dataPedido
        -Date prazoProducao
        -Date prazoEntrega
        -Date dataEntrega
        -StatusEncomenda status
        -double valorTotal
        +registrar() void
        +atualizarStatus() void
        +cancelar() void
        +registrarEntrega() void
        +calcularTotal() double
        +calcularValorPendente() double
    }
    class ItemEncomenda {
        -int quantidade
        -String descricaoPersonalizacao
        -double valorUnitario
        +cadastrar() void
        +atualizar() void
    }
    class Orcamento {
        -int id
        -Date dataEmissao
        -double valor
        -Date validade
        -boolean aprovado
        +elaborar() void
        +enviarAoCliente() void
        +aprovar() void
        +recusar() void
    }
    class Alteracao {
        -int id
        -Date data
        -String descricao
        +registrar() void
    }
    class Pagamento {
        -int id
        -Date data
        -double valor
        -String formaPagamento
        +registrar() void
    }
    class StatusEncomenda {
        <<enumeration>>
        AGUARDANDO_APROVACAO
        AGUARDANDO_CONFIRMACAO
        AGUARDANDO_PRODUCAO
        EM_PRODUCAO
        AGUARDANDO_RETIRADA_ENVIO
        ENTREGUE
        CANCELADA
    }

    Usuario <|-- Atendente
    Usuario <|-- ResponsavelProducao
    Usuario <|-- Administrador

    Atendente "1" --> "0..*" Encomenda : registra
    ResponsavelProducao "0..1" --> "0..*" Encomenda : produz
    Cliente "1" --> "0..*" Encomenda : faz
    Encomenda "1" --> "1..*" Orcamento : possui
    Encomenda "1" *-- "1..*" ItemEncomenda : contem
    Encomenda "1" *-- "0..*" Alteracao : tem
    Encomenda "1" --> "0..*" Pagamento : recebe
    ItemEncomenda "0..*" --> "1" Produto : refere-se a
    Encomenda --> StatusEncomenda : status
```

## Classes

| Classe | Descrição | Requisitos / regras |
| --- | --- | --- |
| **Usuario** (abstrata) | Dados de acesso comuns a todos os usuários internos. | RF11 |
| **Atendente** | Cadastra clientes, registra encomendas e elabora orçamentos. | RF01, RF03, RF04 |
| **ResponsavelProducao** | Consulta as especificações e atualiza a produção. | RF07 |
| **Administrador** | Gerencia usuários e consulta informações administrativas. | RF11 |
| **Cliente** | Pessoa que faz as encomendas. | RF01, RN01 |
| **Produto** | Tipo de produto, com preço base e opções de personalização. | RF02 |
| **Encomenda** | Classe central: prazos, status e valor total. | RF03, RF07, RF08, RF10, RN03, RN05, RN06, RN07, RN08 |
| **ItemEncomenda** | Produto incluído na encomenda, com quantidade e personalização. | RF03, RN02 |
| **Orcamento** | Valor estimado enviado ao cliente para aprovação ou recusa. | RF04, RF05, RN03 |
| **Alteracao** | Registro de cada alteração solicitada, mantendo o histórico. | RF06, RN04 |
| **Pagamento** | Pagamentos de uma encomenda; o pendente é calculado pela encomenda. | RF09 |
| **StatusEncomenda** (enumeração) | Situações possíveis da encomenda. | RF07, RN05 |

## Relacionamentos

| Relacionamento | Tipo | Multiplicidade | Significado |
| --- | --- | --- | --- |
| Atendente, ResponsavelProducao, Administrador → Usuario | Herança | — | Os perfis herdam os dados de acesso. |
| Cliente — Encomenda | Associação | 1 : 0..* | Todo cliente pode ter várias encomendas; toda encomenda tem um cliente (RN01). |
| Atendente — Encomenda | Associação | 1 : 0..* | Cada encomenda é registrada por um atendente. |
| ResponsavelProducao — Encomenda | Associação | 0..1 : 0..* | A encomenda ganha um responsável quando entra em produção. |
| Encomenda ◆— ItemEncomenda | Composição | 1 : 1..* | A encomenda tem ao menos um item (RN02). |
| ItemEncomenda — Produto | Associação | 0..* : 1 | Cada item se refere a um produto. |
| Encomenda — Orcamento | Associação | 1 : 1..* | Uma alteração pode exigir novo orçamento (RN04). |
| Encomenda ◆— Alteracao | Composição | 1 : 0..* | As alterações formam o histórico da encomenda. |
| Encomenda — Pagamento | Associação | 1 : 0..* | Sinal, parcelas e quitação. |

## Observações

- O cancelamento só muda o status para `CANCELADA`, sem apagar a encomenda (RN07).
- A produção só começa com orçamento aprovado e pedido confirmado (RN03).
- O cancelamento só é permitido antes da produção (RN08).

## Casos de uso → métodos

| Caso de uso | Métodos |
| --- | --- |
| UC01 | `Usuario.fazerLogin()`, `Usuario.fazerLogout()` |
| UC02 | `Administrador.gerenciarUsuarios()`, `Administrador.consultarInfosAdm()` |
| UC03 | `Atendente.cadastrarCliente()`, `Cliente.cadastrar()` |
| UC04 | `Produto.cadastrar()` |
| UC05 | `Atendente.registrarEncomenda()`, `Encomenda.registrar()`, `ItemEncomenda.cadastrar()` |
| UC06 | `Orcamento.elaborar()`, `Orcamento.enviarAoCliente()`, `Encomenda.calcularTotal()` |
| UC07 | `Orcamento.aprovar()`, `Orcamento.recusar()`, `Alteracao.registrar()` |
| UC08 | `Encomenda.atualizarStatus()`, `Encomenda.registrarEntrega()`, `ResponsavelProducao.consultarEspecificacoes()` |
| UC09 | `Pagamento.registrar()`, `Encomenda.calcularValorPendente()` |
| UC10 | `Encomenda.cancelar()` |
| UC11 | `Cliente.consultarEncomendas()` |
