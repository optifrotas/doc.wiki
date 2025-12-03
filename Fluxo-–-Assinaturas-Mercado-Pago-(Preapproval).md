```mermaid
flowchart TD
    A[Usuário inicia assinatura] --> B[Redireciona ao Mercado Pago]
    B --> C[Usuário autoriza cobrança]
    C --> D[MP retorna status]
    D --> E{Aprovado?}
    E -->|Não| F[Assinatura pendente/expirada]
    E -->|Sim| G[Ativar módulos pagos]
    G --> H[Renovações automáticas]
```
