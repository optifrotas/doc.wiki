```mermaid
flowchart TD
    A[Upload de Documento] --> B[Validar extensão e tamanho]
    B --> C[Armazenar arquivo]
    C --> D[Salvar metadados]
    D --> E[Agendar alerta de vencimento]
    E --> F[Exibir em documentos do veículo]
```
