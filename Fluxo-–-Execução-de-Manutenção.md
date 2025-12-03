```mermaid
flowchart TD
    A[Identificar manutenção pendente] --> B[Selecionar veículo]
    B --> C[Confirmar tipo: preventiva ou corretiva]
    C --> D[Registrar execução]
    D --> E[Atualizar Km atual da manutenção]
    E --> F[Reagendar próxima manutenção]
    F --> G[Gerar notificação]
```