# Diagrama de Classes — Sistema de Gestão de Encomendas Personalizadas

![Diagrama de classes](Diagrama-de-classes.drawio.png)


O diagrama representa as principais entidades do sistema, seus atributos, métodos e relacionamentos, com base nos requisitos funcionais (RF01–RF10) e nas regras de negócio (RN01–RN07).

## Classes

| Classe | Descrição | Requisitos / regras |
|---|---|---|
| **Usuario** (abstrata) | Reúne os dados de acesso comuns a todos os usuários internos do sistema. Não é instanciada diretamente. | RNF06 |
| **Atendente** | Cadastra clientes, registra encomendas, elabora orçamentos e acompanha as solicitações. | RF01, RF03, RF04 |
| **ResponsavelProducao** | Consulta as especificações dos pedidos e atualiza o andamento da produção. | RF07 |
| **Administrador** | Gerencia os usuários e as configurações do sistema e consulta informações administrativas. | RNF06 |
| **Cliente** | Pessoa que faz as encomendas. Guarda os dados de contato. | RF01, RN01 |
| **Produto** | Tipo de produto oferecido, com preço base e opções de personalização. | RF02 |
| **Encomenda** | Classe central do sistema. Registra o pedido, os prazos, o status e o valor total. | RF03, RF07, RF08, RF10, RN03, RN05, RN06, RN07 |
| **ItemEncomenda** | Cada produto incluído em uma encomenda, com quantidade e descrição da personalização. | RF03, RN02 |
| **Orcamento** | Valor estimado do pedido, enviado ao cliente para aprovação ou recusa. | RF04, RF05, RN03 |
| **Alteracao** | Registro de cada alteração solicitada pelo cliente, mantendo o histórico. | RF06, RN04 |
| **Pagamento** | Pagamentos realizados para uma encomenda. O valor pendente é calculado pela encomenda. | RF09 |
| **StatusEncomenda** (enumeração) | Situações possíveis de uma encomenda ao longo do seu ciclo de vida. | RF07, RN05 |

## Relacionamentos

| Relacionamento | Tipo | Multiplicidade | Significado |
|---|---|---|---|
| Atendente, ResponsavelProducao, Administrador → Usuario | Herança | — | Os três perfis herdam os dados de acesso e o login de Usuario. |
| Cliente — Encomenda | Associação | 1 : 0..* | Um cliente pode fazer várias encomendas; toda encomenda pertence a um cliente (RN01). |
| Atendente — Encomenda | Associação | 1 : 0..* | Cada encomenda é registrada por um atendente. |
| ResponsavelProducao — Encomenda | Associação | 0..1 : 0..* | A encomenda passa a ter um responsável quando entra em produção. |
| Encomenda ◆— ItemEncomenda | Composição | 1 : 1..* | Uma encomenda tem pelo menos um item; o item não existe sem a encomenda. |
| ItemEncomenda — Produto | Associação | 0..* : 1 | Cada item se refere a um produto do catálogo. |
| Encomenda — Orcamento | Associação | 1 : 1..* | Uma encomenda pode ter vários orçamentos, pois uma alteração pode exigir um novo (RN04). |
| Encomenda ◆— Alteracao | Composição | 1 : 0..* | As alterações fazem parte do histórico da encomenda (RN04). |
| Encomenda — Pagamento | Associação | 1 : 0..* | Uma encomenda pode receber vários pagamentos (sinal, parcelas, quitação). |

## Observações

- O cancelamento (`cancelar()`) apenas muda o status para `CANCELADA`, sem apagar a encomenda, preservando o histórico (RN07).
- A produção só pode começar quando houver um orçamento com `aprovado = true` (RN03).
- O atributo `status` da Encomenda é do tipo `StatusEncomenda`, o que liga a classe à enumeração.
