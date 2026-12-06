# Requisitos do sistema

## Requisitos funcionais

| ID | Requisito | Verificação |
| --- | --- | --- |
| RF01 | O sistema deve permitir cadastrar e consultar clientes. | Cliente cadastrado aparece na consulta. |
| RF02 | O sistema deve permitir cadastrar produtos personalizados. | Produto fica disponível ao registrar encomendas. |
| RF03 | O sistema deve permitir registrar encomendas. | Encomenda criada com itens e status inicial. |
| RF04 | O sistema deve permitir elaborar e registrar orçamentos. | Orçamento vinculado à encomenda, com valor igual à soma dos itens. |
| RF05 | O sistema deve registrar a aprovação ou recusa dos orçamentos. | Orçamento aprovado leva ao próximo status; recusado cancela a encomenda. |
| RF06 | O sistema deve permitir registrar alterações nas encomendas. | Alteração gravada com data e descrição. |
| RF07 | O sistema deve permitir atualizar o status de cada pedido, incluindo confirmar o pedido, registrar a entrega e cancelar. | O status só muda por transições válidas. |
| RF08 | O sistema deve permitir registrar prazos de produção e entrega. | Prazos gravados e exibidos na encomenda. |
| RF09 | O sistema deve permitir registrar pagamentos e valores pendentes. | Pendente = total − soma dos pagamentos. |
| RF10 | O sistema deve permitir consultar o histórico e pesquisar as encomendas. | Filtros por cliente, período, prazo e situação retornam o resultado correto. |
| RF11 | O sistema deve permitir login de usuários e controlar o acesso conforme o perfil. | Cada perfil acessa só as suas funções. |

## Requisitos não funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF01 | Usabilidade | As operações principais (registrar encomenda, orçamento, atualizar status) são concluídas em até 3 telas ou etapas. |
| RNF02 | Persistência | Os dados cadastrados são gravados de forma persistente e não se perdem ao encerrar o sistema. |
| RNF03 | Segurança e privacidade | Os dados pessoais dos clientes só são acessados por usuários autenticados, em conformidade com a LGPD (Lei 13.709/2018). |
| RNF04 | Confiabilidade | Os dados obrigatórios e os formatos (telefone, e-mail) são validados antes de registrar uma encomenda. |
| RNF05 | Desempenho | As consultas respondem em até 2 segundos. |
| RNF06 | Segurança | O acesso às funções administrativas é controlado conforme o perfil do usuário. |
