---
title: Operador OpenTelemetry para Kubernetes
linkTitle: Operador Kubernetes
description:
  Uma implementação de um Operador Kubernetes que gerencia coletores e a
  auto-instrumentação das cargas de trabalho usando bibliotecas de
  instrumentação do OpenTelemetry.
aliases:
  - /docs/operator
  - /docs/k8s-operator
  - /docs/platforms/kubernetes-operator
redirects:
  - { from: /docs/operator/*, to: ':splat' }
  - { from: /docs/k8s-operator/*, to: ':splat' }
  - { from: /docs/platforms/kubernetes-operator/*, to: ':splat' }
---

## Introdução

O
[Operador OpenTelemetry](https://github.com/open-telemetry/opentelemetry-operator)
é uma implementação de um
[Operador Kubernetes](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/).

O operador gerencia:

- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)
- [auto-instrumentação das cargas de trabalho usando bibliotecas de instrumentação do OpenTelemetry](https://github.com/open-telemetry/opentelemetry-operator#opentelemetry-auto-instrumentation-injection)

## Primeiros passos

Para instalar o operador em um cluster existente, certifique-se de ter o
[`cert-manager`](https://cert-manager.io/docs/installation/) instalado e
execute:

```bash
kubectl apply -f https://github.com/open-telemetry/opentelemetry-operator/releases/latest/download/opentelemetry-operator.yaml
```

Depois que o deployment `opentelemetry-operator` estiver pronto, crie uma
instância do OpenTelemetry Collector (otelcol), como:

```console
$ kubectl apply -f - <<EOF
apiVersion: opentelemetry.io/v1beta1
kind: OpenTelemetryCollector
metadata:
  name: simplest
spec:
  config:
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318
    processors:
      memory_limiter:
        check_interval: 1s
        limit_percentage: 75
        spike_limit_percentage: 15
      batch:
        send_batch_size: 10000
        timeout: 10s

    exporters:
      # NOTA: Antes da v0.86.0 use `logging` em vez de `debug`.
      debug: {}

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [debug]
EOF
```

{{% alert title="Note" %}}

Por padrão, o `opentelemetry-operator` usa a
[imagem `opentelemetry-collector`](https://github.com/open-telemetry/opentelemetry-collector-releases/pkgs/container/opentelemetry-collector-releases%2Fopentelemetry-collector).
Quando o operador é instalado usando
[charts do Helm](/docs/platforms/kubernetes/helm/), é usada a
[imagem `opentelemetry-collector-k8s`](https://github.com/open-telemetry/opentelemetry-collector-releases/pkgs/container/opentelemetry-collector-releases%2Fopentelemetry-collector-k8s).
Se você precisar de algum componente que não esteja presente nessas releases,
talvez seja necessário
[construir seu próprio collector](/docs/collector/custom-collector/).

{{% /alert %}}

Para mais opções de configuração e para configurar a injeção de
auto-instrumentação das cargas de trabalho usando bibliotecas de instrumentação
do OpenTelemetry, consulte
[OpenTelemetry Operator para Kubernetes](https://github.com/open-telemetry/opentelemetry-operator/blob/main/README.md).
