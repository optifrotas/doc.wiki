```mermaid
flowchart TD
    A[Mensagem GPRS/Satelital] --> B[Ingestão]
    B --> C[Normalização do Protocolo]
    C --> D[Validação de dados]
    D --> E{Mensagem completa?}
    E -->|Não| F[Descartar/Log]
    E -->|Sim| G[Salvar Evento]
    G --> H[Publicar no Event Bus]
    H --> I[Atualizar localização]
    I --> J[Atualizar viagem ativa]
    J --> K[Emitir alertas se necessário]

```
