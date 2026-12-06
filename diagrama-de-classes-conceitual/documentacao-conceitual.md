# Diagrama de classes — modelo conceitual

![Modelo conceitual](diagrama-conceitual.png)

*Figura 2 — [IMAGEM: exporte do draw.io com este nome]. Entidades do domínio e seus relacionamentos, sem atributos nem métodos. `Usuario` é abstrata e generaliza `Atendente`, `ResponsavelProducao` e `Administrador`.*

## Código Mermaid (para importar no draw.io)

```mermaid
classDiagram
    class Usuario {
        <<abstract>>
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
```

## Entidades e casos de uso

| Entidade | Casos de uso que a manipulam |
| --- | --- |
| Usuario e perfis | UC01, UC02 |
| Cliente | UC03, UC05 |
| Produto | UC04, UC05 |
| Encomenda | UC05, UC07, UC08, UC10, UC11 |
| ItemEncomenda | UC05 |
| Orcamento | UC06, UC07 |
| Alteracao | UC07 |
| Pagamento | UC09 |
