# observability-base

Base reutilizável de observabilidade em Docker Compose, para um servidor com várias aplicações:

| Serviço | Papel |
| --- | --- |
| [Grafana Alloy](https://grafana.com/docs/alloy/) | Coletor único: recebe OTLP das aplicações, lê os logs de todos os containers e coleta métricas do host e dos containers |
| [Prometheus](https://prometheus.io/) | Métricas |
| [Loki](https://grafana.com/docs/loki/) | Logs |
| [Tempo](https://grafana.com/docs/tempo/) | Traces |
| [Grafana](https://grafana.com/docs/grafana/) | Interface, com fontes e dashboard já provisionados |

Este repositório não guarda nenhum dado de ambiente (hostname, IP, senha, e-mails). Cada servidor tem o próprio `.env`, que fica fora do Git.

## Como funciona

```
 Internet ──► proxy (ex.: Cloudflare Tunnel + Traefik) ──► grafana
                                                             │  rede obs_net
                                  prometheus ◄── alloy ──► loki
                                                   │  └────► tempo
           app A ── OTLP ─────────────────────────►│
           app B ── OTLP ─────────────────────────►│
           todos os containers ── logs (socket do Docker)
```

- **`obs_net`** é uma rede Docker externa e funciona como contrato. A aplicação que entra nela envia OTLP para `alloy:4317` (gRPC) ou `alloy:4318` (HTTP). Stack e aplicações sobem e caem de forma independente.
- **Nenhuma porta é publicada no host.** Só o Grafana entra na rede do proxy (`PROXY_NETWORK`), com labels do Traefik.
- **Os logs de todos os containers chegam sem mudar as aplicações.** Linhas em JSON com `level` e `trace_id` ganham filtro por nível e link direto para o trace.

Retenção padrão: 15 dias de métricas (teto de 8 GB) e logs, 7 dias de traces. A soma dos limites de memória é de cerca de 2,3 GB.

## Requisitos

- Linux com Docker Engine e Compose v2.24 ou mais novo. As imagens têm `linux/amd64` e `linux/arm64`.
- Um proxy reverso na rede `PROXY_NETWORK`. O padrão é Traefik em `tunnel_net`, com entrypoint `web`.
- TLS e autenticação na frente do Grafana. Por exemplo, Cloudflare Tunnel com Cloudflare Access.

## Instalação no servidor

```bash
git clone https://github.com/LucasArcega/observability-base.git ~/observability
cd ~/observability

docker network create obs_net        # uma vez por servidor; "already exists" é esperado depois
cp .env.example .env
openssl rand -hex 24                 # use como GRAFANA_ADMIN_PASSWORD
nano .env                            # GRAFANA_HOST, GRAFANA_ADMIN_PASSWORD, PROXY_NETWORK, OBS_HOSTNAME

docker compose up -d
docker compose ps
```

Na primeira subida, o Alloy lê todo o histórico de log dos containers. O Loki recusa linhas com mais de 7 dias (`timestamp too old` no log do Alloy). Esse erro é esperado e para sozinho.

### Publicar o Grafana (Cloudflare Tunnel + Access)

1. **Zero Trust → Networks → Tunnels →** túnel do servidor **→ Public hostname**: o `GRAFANA_HOST`, tipo `HTTP`, URL `traefik:80`.
2. **Zero Trust → Access → Applications → Add → Self-hosted**: domínio igual ao `GRAFANA_HOST` e política *Allow* com os e-mails liberados.
3. Teste numa janela anônima. Deve aparecer primeiro a tela do Access e depois o login do Grafana.
4. Depois do primeiro login, crie uma conta nominal de administrador e troque a senha do `admin`, ou desative essa conta.

### Conferir

```bash
docker compose ps                                   # prometheus e grafana "healthy"; os demais "running"
docker stats --no-stream | grep observability        # memória dentro dos limites
ss -tlnp | grep -E ':(3000|3100|3200|4317|4318|9090|12345)\b'   # nada deve aparecer

# Prontidão de Loki, Tempo e Alloy (as imagens não trazem wget/curl)
for u in loki:3100/ready tempo:3200/ready alloy:12345/-/ready; do
  docker run --rm --network obs_net curlimages/curl -s "http://$u"; echo " <- $u"
done
```

No Grafana, a pasta **Observability → Visão geral** mostra host, containers, aplicações e erros. Em **Connections → Data sources**, Prometheus, Loki e Tempo devem passar no *Test*.

## Conectar uma aplicação

Os logs já chegam pelo socket do Docker. Para métricas e traces, inclua no Compose da aplicação:

```yaml
services:
  api:
    networks: [default, obs_net]
    environment:
      OTEL_EXPORTER_OTLP_ENDPOINT: http://alloy:4318
      OTEL_EXPORTER_OTLP_PROTOCOL: http/protobuf
      OTEL_SERVICE_NAME: minha-app-api
      OTEL_RESOURCE_ATTRIBUTES: deployment.environment=production

networks:
  obs_net:
    external: true
    name: obs_net
```

Boas práticas para a aplicação:

- Log em **stdout, em JSON**, com `level` e, quando houver trace ativo, `trace_id` e `span_id`. O Alloy transforma `level` em label e guarda `trace_id` como metadado, o que liga o log ao trace no Grafana.
- `service.name` estável e único por aplicação. Ele vira o label `service_name` no Prometheus e no Loki.
- Nunca colocar como atributo ou label valores de alta cardinalidade: id de usuário, e-mail, URL com query string.

Teste rápido de envio, sem aplicação:

```bash
docker run --rm --network obs_net ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
  traces --otlp-endpoint alloy:4318 --otlp-http --otlp-insecure --service teste-otlp --duration 5s
```

Depois, em Explore → Tempo, procure por `service.name = teste-otlp`.

## Operação

| Tarefa | Comando |
| --- | --- |
| Atualizar a configuração | `git pull && docker compose up -d` (recria só o que mudou) |
| Recarregar o Alloy sem reiniciar | `docker compose restart alloy` |
| Ver logs da stack | `docker compose logs -f --tail 100 <serviço>` |
| Parar | `docker compose down` (mantém os dados) |
| Apagar tudo, inclusive dados | `docker compose down -v` (irreversível) |

**Atualizar imagens:** troque a tag **e** o `@sha256:` juntos no `docker-compose.yml` e confira que o índice tem `linux/arm64` e `linux/amd64`. Leia as notas de versão antes de subir de versão principal (Tempo 2 → 3 mudou a configuração, por exemplo).

**Dados:** ficam nos volumes `observability_*`. Para backup, use um snapshot do disco ou `docker run --rm -v observability_grafana_data:/d -v $PWD:/b alpine tar czf /b/grafana.tgz -C /d .`. Só os dashboards criados pela interface ficam no volume do Grafana: os provisionados estão neste repositório.

**Rotação dos logs do Docker:** os serviços desta stack já têm limite (10 MB × 3). Nos demais containers do servidor, configure `/etc/docker/daemon.json` com `"log-driver": "json-file", "log-opts": {"max-size": "10m", "max-file": "3"}`. Essa mudança afeta todos os containers e exige `systemctl restart docker`.

## Segurança

- O Alloy monta o socket do Docker e o do containerd, mesmo `:ro`. Esses sockets dão controle total do daemon a quem dominar o container. Por isso ele usa imagem oficial fixada por digest, não publica portas e fica só na `obs_net`. Sem esses sockets não há logs com nomes de serviço nem métricas por container.
- Loki, Tempo e Prometheus não têm autenticação e não devem ser expostos. Só a `obs_net` os alcança.
- O Grafana não aceita cadastro nem acesso anônimo. A proteção de fora fica no proxy (Cloudflare Access ou equivalente).

## Teste local (Docker Desktop)

```bash
docker network create obs_net
docker network create obs_test_proxy
cp .env.example .env   # GRAFANA_HOST=localhost, GRAFANA_PROTOCOL=http, GRAFANA_COOKIE_SECURE=false,
                       # PROXY_NETWORK=obs_test_proxy e uma senha qualquer
docker compose -f docker-compose.yml -f compose.dockerdesktop.yml up -d
```

O Grafana abre em http://127.0.0.1:3301. O override remove o `rslave` (o `/` do Docker Desktop não é *shared mount*) e publica essa porta só no localhost. Não use esse override no servidor.

## Estrutura

```
docker-compose.yml               stack
compose.dockerdesktop.yml        override só para teste local
.env.example                     variáveis por servidor
alloy/config.alloy               pipelines de coleta
prometheus/prometheus.yml        OTLP, out-of-order e self-scrape
loki/loki.yaml                   armazenamento e retenção de logs
tempo/tempo.yaml                 receptor OTLP e retenção de traces
grafana/grafana.ini              segurança e URL
grafana/provisioning/            fontes e provedor de dashboards
grafana/dashboards/overview.json dashboard "Visão geral"
```
