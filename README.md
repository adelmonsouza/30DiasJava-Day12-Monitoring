# Day 12/30 — Monitoring Service with Prometheus & Grafana

> **Prometheus, Grafana, Alertmanager e runbooks padronizados dão observabilidade operacional ao ecossistema Spring Boot.**

## 📚 Overview

Este projeto implementa um **Monitoring Service** com métricas padronizadas, dashboards versionados e alertas acionáveis para todo o ecossistema Spring Boot.

## 📡 Features

- **Prometheus Operator** com scrape configs automáticos para todos os microsserviços (`/actuator/prometheus`)
- **Dashboards Grafana** opinativos (Finance, Reporting, Observability) versionados em `monitoring/dashboards/*.json`
- **Alertmanager** integrado ao Slack/Email com escalonamento por severidade (warning → time responsável, critical → on-call)
- **SLO Tracker**: availability e latency definidos por serviço (ex.: 99.5% availability, P95 < 200 ms)
- **Runbooks** linkados diretamente nas anotações de alerta

## 💡 Why it matters

- Visibilidade unificada: engenharia, produto e operações olham para os mesmos painéis
- Alertas priorizados (sem ruído) com contexto completo e passos de mitigação
- Base para evolução: contratos de métricas permitem comparar serviços sem surpresa

## 🚀 Quick Start

### Prerequisites

- Java 21+
- Maven 3.8+
- Docker & Docker Compose

### Installation

```bash
# Clone o repositório
git clone https://github.com/adelmonsouza/30DiasJava-Day12-Monitoring.git
cd 30DiasJava-Day12-Monitoring

# Start monitoring stack
docker-compose up -d

# Prometheus: http://localhost:9090
# Grafana: http://localhost:3000 (admin/admin)
# Alertmanager: http://localhost:9093
```

### Configuration

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
    distribution:
      percentiles-histogram:
        http.server.requests: true
```

## 🧩 Implementation Notes

- **Metrics contracts**: starter `monitoring-service-starter` adiciona métricas (`http.server.requests`, `custom.*`) com tags padrão (`service`, `tenant`, `environment`)
- **Recording rules** em `monitoring/prometheus/rules/` calculam SLOs e backlog (queue size, export duration)
- **Dashboard-as-code**: JSON + `grafana-toolkit`/Terraform para importar/exportar versões
- **Alert templates** com labels (`team`, `runbook`, `severity`) e anotação com `grafana.com/d/<dashboard-id>`
- **Synthetic probes**: `monitoring-prober` chama endpoints críticos a cada 30 s (health check e fluxos essenciais)

## ✅ Daily checklist

- Prometheus scraping ativo (targets `UP`) e TSDB saudável
- Alertmanager silencioso (sem alertas pendentes) ou incidentes resolvidos
- Painéis Grafana atualizados com notas de deploy e SLO compliance

## 📚 Documentation

- **Blog post**: https://enouveau.io/blog/2025/11/12/monitoring-service.html
- **Series**: [#30DiasJava](https://github.com/adelmonsouza/30DiasJava)

## 📄 License

MIT License

## 👤 Author

**Adelmon Souza**

- GitHub: [@adelmonsouza](https://github.com/adelmonsouza)
- LinkedIn: [in/adelmonsouza](https://linkedin.com/in/adelmonsouza)

---

**Next episode** → [Day 13/30 — Feature Flags & Experimentation Platform](https://github.com/adelmonsouza/30DiasJava-Day13-FeatureFlags)
