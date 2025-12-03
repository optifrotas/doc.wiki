```mermaid
flowchart TD
    A[Programar Viagem] --> B[Selecionar Veículo]
    A --> C[Selecionar Condutor]
    B --> D[Definir Data/Hora]
    C --> D
    D --> E{Condições Atendidas?}
    E -->|Não| F[Exibir Erro: CNH Vencida / Veículo Indisponível]
    E -->|Sim| G[Salvar Viagem Programada]
    G --> H[Iniciar Viagem]
    H --> I[Capturar Km Inicial]
    I --> J[Finalizar Viagem]
    J --> K[Registrar Km Final]
    K --> L[Recalcular métricas do veículo e condutor]
    L --> M[Gerar alertas de manutenção se necessário]
```