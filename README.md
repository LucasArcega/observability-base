# observability-base

Base reutilizável de observabilidade em Docker Compose: Grafana, Loki (logs), Tempo (traces), Prometheus (métricas) e Grafana Alloy (coletor).

Qualquer aplicação no mesmo servidor entra na rede Docker `obs_net` e envia OTLP para `alloy:4317` (gRPC) ou `alloy:4318` (HTTP). Os logs dos containers são coletados sem mudança nas aplicações.

Cada servidor tem o próprio `.env`, fora do Git. Este repositório não contém segredos, IPs nem dados de nenhum ambiente.

> Em construção. O Compose, as configurações e o guia de operação ainda vão chegar.
