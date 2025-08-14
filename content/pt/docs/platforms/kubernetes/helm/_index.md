---
title: OpenTelemetry Helm Charts
linkTitle: Helm Charts
---

## Introdução

O [Helm](https://helm.sh/) é uma solução de linha de comando (CLI) para
gerenciar aplicações no Kubernetes.

Se você optar por usar o Helm, poderá utilizar os
[Helm Charts do OpenTelemetry](https://github.com/open-telemetry/opentelemetry-helm-charts)
para gerenciar as instalações do [OpenTelemetry Collector](/docs/collector),
[OpenTelemetry Operator](/docs/platforms/kubernetes/operator) e
[OpenTelemetry Demo](/docs/demo).

Adicione o repositório Helm do OpenTelemetry com:

```sh
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
```
