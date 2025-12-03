# Arquitetura de Telemetria
Documento visual e técnico com o diagrama da arquitetura recomendada (operacional + analítico) para telemetria vendor-agnostic (Traccar, OnixSat, etc.). Inclui descrições dos componentes, fluxos de dados e recomendações de implantação.

## Diagrama (visão geral)

```mermaid
---
config:
  look: handDrawn
  theme: forest
  layout: elk
---
flowchart LR
  subgraph devices [Rastreadores / Provedores]
    D1[Traccar]
    D2[OnixSat]
    D3[Outros]
  end

  subgraph adapters [Adapters / Gateways]
    A1[Adapter TCP/UDP]
    A2[Webhook / HTTP Adapter]
    A3[MQTT Adapter]
  end

  subgraph kafka [Event Bus Kafka]
    Kraw[telemetry.raw]
    Knorm[telemetry.normalized]
    Kpersist[telemetry.persistence]
    Kdlq[telemetry.dlq]
  end

  subgraph normalizer [Normalizer & Enrichment]
    N[Normalizer 'ts_fix, deviceRegistry, geocoding']
  end

  subgraph persistence [Persistence Layer]
    TS[TimescaleDB + PostGIS 'telemetry_location / telemetry_event']
    OLTP[PostgreSQL 'domain: vehicles, drivers, geofences']
  end

  subgraph replication [OLAP Replication]
    KafkaConnect[Kafka Connect / Materialized Views]
    CH[ClickHouse 'analytics']
  end

  subgraph ops [Observability & Ops]
    Prom[Prometheus/Grafana]
    Jaeg[Jaeger]
    Loki[Loki/Opensearch]
  end

  %% flows
  D1 -->|protocols| A1
  D2 -->|webhook| A2
  D3 -->|mqtt| A3

  A1 -->|publish| Kraw
  A2 -->|publish| Kraw
  A3 -->|publish| Kraw

  Kraw --> N
  N -->|normalized events| Knorm
  Knorm -->|persistence messages| Kpersist
  Knorm --> Kdlq

  Kpersist -->|consumer| TS
  Kpersist -->|consumer| OLTP

  TS --> KafkaConnect
  KafkaConnect --> CH

  TS -->|metrics/logs| Prom
  N -->|traces| Jaeg
  A1 -->|logs| Loki

  clickhouseMetrics([Metrics/BI Dashboards]) --> CH
  Prom -->|alerts| Ops[Ops team]
```

---

## Componentes e responsabilidades

* **Rastreadores / Provedores**: dispositivos físicos e provedores (Traccar, OnixSat). Podem enviar `position` e `event` (separados) ou mensagens unificadas.

* **Adapters / Gateways**: expõem portas TCP/UDP, endpoints HTTP e filas MQTT. Responsabilidade:

  * autenticar provedores
  * normalizar envelope mínimo (tenant/providerId)
  * publicar no tópico `telemetry.raw`

* **Kafka (Event Bus)**:

  * tópicos principais: `telemetry.raw`, `telemetry.normalized`, `telemetry.persistence`, `telemetry.dlq`
  * garante desacoplamento, replay e escalabilidade

* **Normalizer & Enrichment**:

  * extrai `ts_fix` com estratégia por provider
  * resolve `providerDeviceId` → `vehicleId` via Device Registry
  * enriquece com geocoding, driver mapping, cálculo preliminar (ex.: delta odometer)
  * publica `telemetry.normalized` com DTO canônico

* **PersistenceMapper / TimescaleDB + PostGIS**:

  * recebe mensagens de persistência e grava nas tabelas `telemetry_location` (hypertable) e `telemetry_event`
  * mantém `raw` JSONB para replay
  * usa `geom` gerado (geometry(Point,4326)) e índices GiST

* **PostgreSQL (Core/domain)**:

  * entidades do domínio (vehicle, driver, tenant, geofence)
  * relações, regras de negócio e APIs

* **Kafka Connect / Materialized Views → ClickHouse**:

  * replica dados relevantes (mensagens compactas) para ClickHouse para OLAP
  * permite análises massivas com baixa latência

* **ClickHouse**:

  * tabelas colunar otimizadas para BI (fact_location_daily, aggregated_kpis)

* **Observability & Ops**:

  * métricas: ingest rate, kafka lag, % ts_inferred
  * tracing: request flow across adapters and normalizer
  * logs centralizados e DLQ monitoramento

---

## Fluxos principais (resumidos)

1. **Ingest (device → raw topic)**

   * Adapter recebe payload e publica em `telemetry.raw` com metadata (provider, tenant, receivedAt).

2. **Normalize & Enrich**

   * Consumer do `telemetry.raw` executa `Normalizer`:

     * extrai `ts_fix` (preferência: fixTime/eventTime → deviceTime → serverTime → ts_received)
     * monta `TelemetryEvent` canônico
     * resolve `vehicleId` no Device Registry
     * publica `telemetry.normalized`

3. **Persist**

   * Persistence consumer consome `telemetry.normalized` e mapeia para:

     * `telemetry_location` (se payload contém posição)
     * `telemetry_event` (se payload contém eventos/discrete signals)

4. **Replicate for Analytics**

   * Kafka Connect / materialized views exportam para ClickHouse para relatórios rápidos e ML

5. **Operators & Monitoring**

   * métricas e alertas em Prometheus/Grafana; tracing em Jaeger; logs em Loki

---

## Recomendações de deploy e sizing (práticas)

* **Kubernetes**: deploy de adapters/normalizer/persistence como deployments com HPA baseado em lag/throughput.
* **Kafka**: RF=3; topics particionados por tenant/vehicle para throughput.
* **Timescale**: hypertable particionado por `ts_fix`; compress older chunks after 30d; retention policy 365d (ajustável).
* **ClickHouse**: particionamento por mês (`toYYYYMM(ts_fix)`), materialized views para ingest de Kafka.
* **Backups**: pg_basebackup + WAL for Timescale; ClickHouse backups por partição.
* **Security**: mTLS + tokens para endpoints provider; RBAC para DBs.

---

## Observability mínima (métricas essenciais)

* ingest_rate (msg/s) por provider
* kafka_lag per topic/partition
* % messages with ts_fix inferred
* normalized -> persisted latency (p95/p99)
* dlq_rate
* disk_usage hypertable / chunk sizes

---

## Checklist de validação pós-deploy

*

---

## Arquivos e artefatos de entrega

* `db/timescale/telemetry_schema.sql` (DDL)
* `kafka/schemas/telemetry.normalized.avsc` (schema Avro/JSON)
* `kafka/fixtures/traccar/*.json` e `onixsat/*.json` (contract fixtures)
* `k8s/deployments/*.yaml` (adapters, normalizer, persistence)
* `docs/runbook-telemetry.md` (runbooks e playbooks)

---
