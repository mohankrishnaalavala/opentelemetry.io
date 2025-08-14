---
title: Alocador de Alvos
description:
  Uma ferramenta para distribuir alvos do PrometheusReceiver em todas as
  instâncias implantadas do Collector
cSpell:ignore: labeldrop labelmap statefulset
---

O Operador OpenTelemetry vem com um componente opcional, o
[Alocador de Alvos (Target Allocator)](https://github.com/open-telemetry/opentelemetry-operator/tree/main/cmd/otel-allocator)
(TA). Em poucas palavras, o TA é um mecanismo para desacoplar as funções de
descoberta de serviços e coleta de métricas do Prometheus, permitindo que elas
sejam escaladas independentemente. O Collector gerencia métricas do Prometheus
sem precisar instalar o Prometheus. O TA gerencia a configuração do Prometheus
Receiver do Collector.

O TA desempenha duas funções:

1. Distribuição uniforme dos alvos do Prometheus entre um conjunto de Collectors
2. Descoberta de Recursos Personalizados (Custom Resources) do Prometheus

## Primeiros Passos

Ao criar um Recurso Personalizado (Custom Resource - CR) do
OpenTelemetryCollector e definir o TA como habilitado, o Operador criará um novo
deployment e service para fornecer diretivas `http_sd_config` específicas para
cada pod do Collector como parte desse CR. Ele também modificará a configuração
do Prometheus receiver no CR para que use o
[http_sd_config](https://prometheus.io/docs/prometheus/latest/http_sd/)
proveniente do TA. O exemplo a seguir mostra como começar a usar o Alocador de
Alvos:

```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: OpenTelemetryCollector
metadata:
  name: collector-with-ta
spec:
  mode: statefulset
  targetAllocator:
    enabled: true
  config: |
    receivers:
      prometheus:
        config:
          scrape_configs:
          - job_name: 'otel-collector'
            scrape_interval: 10s
            static_configs:
            - targets: [ '0.0.0.0:8888' ]
            metric_relabel_configs:
            - action: labeldrop
              regex: (id|name)
              replacement: $$1
            - action: labelmap
              regex: label_(.+)
              replacement: $$1

    exporters:
      # NOTE: Prior to v0.86.0 use `logging` instead of `debug`.
      debug:

    service:
      pipelines:
        metrics:
          receivers: [prometheus]
          processors: []
          exporters: [debug]
```

Nos bastidores, o Operador OpenTelemetry converterá a configuração do Collector
após a reconciliação no seguinte formato:

```yaml
receivers:
  prometheus:
    config:
      scrape_configs:
        - job_name: otel-collector
          scrape_interval: 10s
          http_sd_configs:
            - url: http://collector-with-ta-targetallocator:80/jobs/otel-collector/targets?collector_id=$POD_NAME
          metric_relabel_configs:
            - action: labeldrop
              regex: (id|name)
              replacement: $$1
            - action: labelmap
              regex: label_(.+)
              replacement: $$1

exporters:
  debug:

service:
  pipelines:
    metrics:
      receivers: [prometheus]
      processors: []
      exporters: [debug]
```

Observe como o Operador remove quaisquer configurações existentes de descoberta
de serviço (por exemplo, `static_configs`, `file_sd_configs`, etc.) da seção
`scrape_configs` e adiciona uma configuração `http_sd_configs` apontando para
uma instância do Target Allocator que ele provisionou.

Para informações mais detalhadas sobre o TargetAllocator, consulte
[TargetAllocator](https://github.com/open-telemetry/opentelemetry-operator/tree/main/cmd/otel-allocator).
