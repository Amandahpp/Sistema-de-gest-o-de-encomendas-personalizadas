# Atores do sistema

O sistema tem quatro perfis de usuário, todos generalizados pelo ator abstrato **Usuário** (login e logout), e um ator externo.

| Ator | Tipo | Responsabilidades |
| --- | --- | --- |
| **Atendente** | Usuário do sistema | Cadastra clientes e produtos, registra encomendas, elabora orçamentos, registra a resposta do cliente, confirma pedidos, registra pagamentos e entregas e cancela encomendas. |
| **Responsável pela produção** | Usuário do sistema | Consulta as especificações dos pedidos e atualiza o andamento da produção (iniciar e concluir). |
| **Administrador** | Usuário do sistema | Gerencia os usuários e as configurações e consulta as informações administrativas. |
| **Cliente** | Ator externo, sem login | Informa o que deseja encomendar, consulta o orçamento e aprova, recusa ou pede alterações. O Atendente registra essas decisões no sistema. |
