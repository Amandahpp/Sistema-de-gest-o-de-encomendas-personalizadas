# Máquina de estados da Encomenda

![Máquina de estados](maquina-de-estados.png)

*Figura 4 — [IMAGEM: exporte do draw.io com este nome]. Notação das transições: `evento [guarda] / ação`.*

## Código Mermaid (para importar no draw.io)

```mermaid
stateDiagram-v2
    direction TB
    state "Aguardando aprovação do orçamento" as AguardandoAprovacao
    state "Aguardando confirmação do pedido" as AguardandoConfirmacao
    state "Aguardando produção" as AguardandoProducao
    state "Em produção" as EmProducao
    state "Aguardando retirada ou envio" as AguardandoRetirada
    state "Entregue" as Entregue
    state "Cancelada" as Cancelada

    [*] --> AguardandoAprovacao : registrar encomenda / elaborar orçamento
    AguardandoAprovacao --> AguardandoAprovacao : solicitar alteração / registrar alteração
    AguardandoAprovacao --> AguardandoConfirmacao : aprovar orçamento
    AguardandoAprovacao --> Cancelada : recusar orçamento
    AguardandoConfirmacao --> AguardandoProducao : confirmar pedido
    AguardandoConfirmacao --> Cancelada : cancelar
    AguardandoProducao --> EmProducao : iniciar produção [orçamento aprovado e pedido confirmado]
    AguardandoProducao --> Cancelada : cancelar
    EmProducao --> AguardandoAprovacao : solicitar alteração / registrar alteração
    EmProducao --> AguardandoRetirada : concluir produção
    AguardandoRetirada --> Entregue : registrar entrega
    Entregue --> [*]
    Cancelada --> [*]
```

## Estados

| Estado | Significado |
| --- | --- |
| Aguardando aprovação do orçamento | Orçamento elaborado e enviado; o cliente ainda não respondeu. |
| Aguardando confirmação do pedido | Orçamento aprovado; falta confirmar o pedido. |
| Aguardando produção | Pedido confirmado, na fila da produção. |
| Em produção | O responsável iniciou a produção. |
| Aguardando retirada ou envio | Produção concluída. |
| Entregue | Pedido entregue ao cliente (estado final). |
| Cancelada | Recusa do orçamento ou cancelamento (estado final). |

## Justificativa

O ciclo de vida da encomenda é o comportamento mais crítico do sistema (RF07, RN03, RN05, RN08). O diagrama mostra a ordem obrigatória das transições, os dois estados finais e os pontos em que a encomenda pode ser cancelada (só antes da produção). A guarda de "iniciar produção" representa a RN03, e o retorno a "Aguardando aprovação" representa a RN04.
