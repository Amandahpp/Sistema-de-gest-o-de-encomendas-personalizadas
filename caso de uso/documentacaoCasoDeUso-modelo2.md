# Casos de uso

![Diagrama de casos de uso](diagrama-de-casos-de-uso.png)

*Figura 1 — [IMAGEM: exporte o diagrama do draw.io com este nome]. Atores: Atendente, Responsável pela produção, Administrador, Usuário (abstrato) e Cliente (externo). UC05 é estendido por UC03; UC08, UC09 e UC10 incluem UC11.*

| UC | Nome | Ator principal | Requisitos e regras |
| --- | --- | --- | --- |
| UC01 | Fazer login | Usuário | RF11 |
| UC02 | Gerenciar usuários e consultar informações administrativas | Administrador | RF11 |
| UC03 | Cadastrar cliente | Atendente | RF01 |
| UC04 | Cadastrar produto | Atendente | RF02 |
| UC05 | Registrar encomenda | Atendente (Cliente secundário) | RF03, RF08, RN01, RN02 |
| UC06 | Elaborar orçamento | Atendente | RF04 |
| UC07 | Aprovar, recusar ou alterar orçamento | Atendente (Cliente secundário) | RF05, RF06, RN03, RN04, RN08 |
| UC08 | Atualizar andamento | Atendente e Responsável pela produção | RF07, RN03, RN05, RN06 |
| UC09 | Registrar pagamento | Atendente | RF09 |
| UC10 | Cancelar encomenda | Atendente | RF07, RN07, RN08 |
| UC11 | Consultar encomendas | Usuário | RF10 |

---

## UC01 — Fazer login
**Ator:** Usuário · **Requisitos:** RF11
- **Pré-condição:** usuário cadastrado.
- **Fluxo principal:** 1) informa e-mail e senha; 2) o sistema valida as credenciais; 3) o sistema libera as funções do perfil.
- **Alternativo:** 2a) credenciais inválidas → mensagem de erro e nova tentativa.
- **Pós-condição:** usuário autenticado.

## UC02 — Gerenciar usuários e consultar informações administrativas
**Ator:** Administrador · **Requisitos:** RF11
- **Pré-condição:** administrador autenticado.
- **Fluxo principal:** 1) escolhe cadastrar, editar ou desativar usuário; 2) informa os dados e o perfil; 3) o sistema salva; 4) pode consultar o resumo de encomendas por status.
- **Alternativo:** 2a) dado obrigatório ausente → erro e nova solicitação.
- **Pós-condição:** usuários atualizados.

## UC03 — Cadastrar cliente
**Ator:** Atendente · **Requisitos:** RF01
- **Pré-condição:** atendente autenticado.
- **Fluxo principal:** 1) informa nome, telefone, e-mail e endereço; 2) o sistema valida; 3) o sistema salva o cliente.
- **Alternativo:** 2a) campo obrigatório vazio ou formato inválido (telefone, e-mail) → erro e nova solicitação.
- **Pós-condição:** cliente cadastrado.

## UC04 — Cadastrar produto
**Ator:** Atendente · **Requisitos:** RF02
- **Pré-condição:** atendente autenticado.
- **Fluxo principal:** 1) informa nome, descrição, preço base e opções de personalização; 2) o sistema salva o produto.
- **Alternativo:** 1a) preço inválido → erro e nova solicitação.
- **Pós-condição:** produto disponível para encomendas.

## UC05 — Registrar encomenda
**Atores:** Atendente (Cliente como ator secundário) · **Requisitos:** RF03, RF08 · **Regras:** RN01, RN02, RN05
- **Pré-condição:** atendente autenticado; existe ao menos um produto.
- **Fluxo principal:** 1) o cliente informa o que deseja; 2) o atendente seleciona o cliente cadastrado; 3) adiciona os itens (produto, quantidade, personalização); 4) informa os prazos de produção e de entrega; 5) o sistema registra a encomenda com status "Aguardando aprovação do orçamento".
- **Alternativos:** 2a) cliente não cadastrado → executa UC03 (extend) e volta ao passo 3; 5a) dado obrigatório incompleto → erro e nova solicitação.
- **Pós-condição:** encomenda registrada.

## UC06 — Elaborar orçamento
**Ator:** Atendente · **Requisitos:** RF04
- **Pré-condição:** encomenda registrada.
- **Fluxo principal:** 1) o sistema soma os valores dos itens; 2) o atendente informa a validade; 3) o sistema registra o orçamento; 4) o atendente envia ao cliente.
- **Alternativo:** 2a) validade em data passada → erro e nova solicitação.
- **Pós-condição:** orçamento aguardando resposta do cliente.

## UC07 — Aprovar, recusar ou alterar orçamento
**Atores:** Atendente (Cliente como ator secundário) · **Requisitos:** RF05, RF06 · **Regras:** RN03, RN04, RN08
- **Pré-condição:** orçamento enviado ao cliente.
- **Fluxo principal:** 1) o cliente consulta o orçamento; 2) o cliente aprova; 3) o atendente registra a aprovação; 4) o sistema muda o status para "Aguardando confirmação do pedido".
- **Alternativos:** 2a) o cliente pede alteração → o atendente registra a alteração, refaz o orçamento (UC06) e volta ao passo 1; 2b) o cliente recusa → o atendente registra a recusa e o sistema muda o status para "Cancelada".
- **Pós-condição:** orçamento aprovado, alterado ou recusado, com histórico registrado.

## UC08 — Atualizar andamento
**Atores:** Atendente e Responsável pela produção · **Requisitos:** RF07 · **Regras:** RN03, RN05, RN06 · **Inclui:** UC11
- **Pré-condição:** encomenda existente.
- **Fluxo principal:** 1) o ator seleciona a encomenda (UC11); 2) o sistema mostra o status atual e a próxima ação possível; 3) o ator executa a ação: o Atendente confirma o pedido ou registra a entrega, e o Responsável inicia ou conclui a produção; 4) o sistema grava o novo status.
- **Alternativos:** 3a) produção sem orçamento aprovado e pedido confirmado → o sistema bloqueia (RN03); 3b) encomenda já Entregue ou Cancelada → o sistema informa que não há mais mudança.
- **Pós-condição:** status atualizado.

## UC09 — Registrar pagamento
**Ator:** Atendente · **Requisitos:** RF09 · **Inclui:** UC11
- **Pré-condição:** encomenda com orçamento aprovado.
- **Fluxo principal:** 1) seleciona a encomenda (UC11); 2) informa valor, data e forma de pagamento; 3) o sistema grava o pagamento e recalcula o valor pendente.
- **Alternativo:** 2a) valor maior que o pendente → erro e nova solicitação.
- **Pós-condição:** pagamento registrado e valor pendente atualizado.

## UC10 — Cancelar encomenda
**Ator:** Atendente · **Requisitos:** RF07 · **Regras:** RN07, RN08 · **Inclui:** UC11
- **Pré-condição:** encomenda existente.
- **Fluxo principal:** 1) seleciona a encomenda (UC11); 2) informa o motivo; 3) o sistema muda o status para "Cancelada", sem apagar a encomenda.
- **Alternativo:** 3a) produção já iniciada → o sistema não permite cancelar.
- **Pós-condição:** encomenda cancelada, histórico preservado.

## UC11 — Consultar encomendas
**Ator:** Usuário · **Requisitos:** RF10 · **Incluído por:** UC08, UC09, UC10
- **Pré-condição:** usuário autenticado.
- **Fluxo principal:** 1) informa um filtro (cliente, período, prazo ou situação); 2) o sistema lista as encomendas; 3) o usuário abre uma e vê itens, orçamento, alterações e pagamentos.
- **Alternativo:** 2a) nenhuma encomenda encontrada → o sistema informa.
- **Pós-condição:** nenhuma alteração de dados.
