# Protótipo — mapa de navegação e telas

## 1. Mapa do site

![Mapa do site](mapa-do-site.png)

*Figura 5 — [IMAGEM: exporte do draw.io com este nome]. Do Menu Principal (T02) o usuário acessa as telas conforme o perfil. T11 é acessada de dentro de T08, T09 e T10 (include).*

```mermaid
flowchart TD
    T01[T01 Login] --> T02[T02 Menu Principal]
    T02 --> T03[T03 Cadastrar Cliente]
    T02 --> T04[T04 Cadastrar Produto]
    T02 --> T05[T05 Registrar Encomenda]
    T02 --> T06[T06 Elaborar Orçamento]
    T02 --> T07[T07 Resposta do Cliente]
    T02 --> T08[T08 Atualizar Andamento]
    T02 --> T09[T09 Registrar Pagamento]
    T02 --> T10[T10 Cancelar Encomenda]
    T02 --> T11[T11 Consultar Encomendas]
    T02 --> T12[T12 Gerenciar Usuários]
    T05 -. extend .-> T03
    T08 -. include .-> T11
    T09 -. include .-> T11
    T10 -. include .-> T11
```

## 2. Telas

| Tela | Caso de uso | Requisitos | Perfil |
| --- | --- | --- | --- |
| T01 Login | UC01 | RF11 | Todos |
| T02 Menu Principal | todos | RF11, RNF01 | Todos (opções por perfil) |
| T03 Cadastrar Cliente | UC03 | RF01 | Atendente |
| T04 Cadastrar Produto | UC04 | RF02 | Atendente |
| T05 Registrar Encomenda | UC05 | RF03, RF08, RN01, RN02 | Atendente |
| T06 Elaborar Orçamento | UC06 | RF04 | Atendente |
| T07 Resposta do Cliente | UC07 | RF05, RF06, RN04, RN08 | Atendente |
| T08 Atualizar Andamento | UC08 | RF07, RN03, RN05, RN06 | Atendente, Responsável |
| T09 Registrar Pagamento | UC09 | RF09 | Atendente |
| T10 Cancelar Encomenda | UC10 | RF07, RN07, RN08 | Atendente |
| T11 Consultar Encomendas | UC11 | RF10 | Todos |
| T12 Gerenciar Usuários | UC02 | RF11 | Administrador |

## 3. Descrição de cada tela

Para cada tela, desenhe um wireframe (draw.io, Figma ou Excalidraw), salve como `T01-login.png`, `T02-menu.png` etc. e coloque a imagem abaixo da descrição.

**T01 — Login.** Campos e-mail e senha, botão Entrar. Mostra erro se as credenciais forem inválidas (UC01, 2a).
![T01](T01-login.png)

**T02 — Menu Principal.** Lista as opções do perfil logado e o botão Sair.
![T02](T02-menu.png)

**T03 — Cadastrar Cliente.** Campos nome, telefone, e-mail e endereço. Mostra os campos inválidos (UC03, 2a).
![T03](T03-cadastrar-cliente.png)

**T04 — Cadastrar Produto.** Campos nome, descrição, preço base e opções de personalização.
![T04](T04-cadastrar-produto.png)

**T05 — Registrar Encomenda.** Seleção do cliente (com atalho para T03), lista de itens (produto, quantidade, personalização) e prazos de produção e entrega.
![T05](T05-registrar-encomenda.png)

**T06 — Elaborar Orçamento.** Mostra os itens e a soma, campo de validade e botão Enviar ao cliente.
![T06](T06-elaborar-orcamento.png)

**T07 — Resposta do Cliente.** Mostra o orçamento e três botões: Aprovar, Solicitar alteração (com campo de descrição) e Recusar.
![T07](T07-resposta-cliente.png)

**T08 — Atualizar Andamento.** Lista a encomenda com o status atual e o botão da próxima ação possível (confirmar pedido, iniciar produção, concluir produção ou registrar entrega).
![T08](T08-atualizar-andamento.png)

**T09 — Registrar Pagamento.** Campos valor, data e forma de pagamento, e mostra o valor total, o pago e o pendente.
![T09](T09-registrar-pagamento.png)

**T10 — Cancelar Encomenda.** Mostra a encomenda, campo de motivo e botão Cancelar. Informa que não é possível cancelar com a produção iniciada.
![T10](T10-cancelar-encomenda.png)

**T11 — Consultar Encomendas.** Filtros (cliente, período, prazo, situação) e lista de resultados, com detalhes ao abrir uma encomenda.
![T11](T11-consultar-encomendas.png)

**T12 — Gerenciar Usuários.** Lista de usuários com criar, editar e desativar, e o resumo de encomendas por status.
![T12](T12-gerenciar-usuarios.png)
