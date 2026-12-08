# Matriz de rastreabilidade

| Requisito / Regra | Caso(s) de uso | Classe(s) principal(is) | Tela(s) |
| --- | --- | --- | --- |
| RF01 | UC03 | `Cliente`, `Atendente` | T03 |
| RF02 | UC04 | `Produto` | T04 |
| RF03 | UC05 | `Encomenda`, `ItemEncomenda` | T05 |
| RF04 | UC06 | `Orcamento` | T06 |
| RF05 | UC07 | `Orcamento` | T07 |
| RF06 | UC07 | `Alteracao` | T07 |
| RF07 | UC08, UC10 | `Encomenda`, `StatusEncomenda` | T08, T10 |
| RF08 | UC05 | `Encomenda` | T05 |
| RF09 | UC09 | `Pagamento`, `Encomenda` | T09 |
| RF10 | UC11 | `Encomenda` | T11 |
| RF11 | UC01, UC02 | `Usuario`, `Administrador` | T01, T02, T12 |
| RN01 | UC05 | `Cliente`, `Encomenda` | T05 |
| RN02 | UC05 | `ItemEncomenda` | T05 |
| RN03 | UC07, UC08 | `Encomenda`, `StatusEncomenda` | T08 |
| RN04 | UC07 | `Alteracao`, `Orcamento` | T07 |
| RN05 | UC08 | `Encomenda`, `StatusEncomenda` | T08 |
| RN06 | UC08 | `Encomenda` | T08 |
| RN07 | UC10 | `Encomenda` | T10 |
| RN08 | UC07, UC10 | `Encomenda` | T07, T10 |

| RNF | Onde é atendido |
| --- | --- |
| RNF01 | Fluxos dos UCs com poucas etapas e telas T01 a T12. |
| RNF02 | Atendido na implementação por um banco de dados relacional. O modelo de domínio já está estruturado para isso: cada classe (Cliente, Produto, Encomenda, ItemEncomenda, Orcamento, Alteracao, Pagamento) vira uma tabela.|
| RNF03 | Login (UC01) e acesso restrito a usuários autenticados. |
| RNF04 | Fluxos de exceção de UC03, UC04, UC05 e UC06. |
| RNF05 | Atendido na implementação com consultas filtradas por cliente, período, prazo e situação (T11), usando índices nesses campos. No protótipo, a tela T11 já define esses filtros. |
| RNF06 | Perfis de `Usuario` e menu por perfil (T02). |
