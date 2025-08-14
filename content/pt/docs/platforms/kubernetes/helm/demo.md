---
title: OpenTelemetry Demo Chart
linkTitle: Demo Chart
---

O [OpenTelemetry Demo](/docs/demo/) é um sistema distribuído baseado em
microsserviços,
projetado para ilustrar a implementação do OpenTelemetry em um ambiente próximo
ao mundo real.
Como parte desse esforço, a comunidade OpenTelemetry criou o
[Helm Chart do OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-helm-charts/tree/main/charts/opentelemetry-demo)
para que ele possa ser facilmente instalado no Kubernetes.

## Configuração

O arquivo `values.yaml` padrão do Helm chart do Demo já está pronto para ser
instalado.
Todos os componentes tiveram seus limites de memória ajustados para otimizar o
desempenho,
o que pode causar problemas se o seu cluster não for grande o suficiente.
A instalação completa está limitada a aproximadamente 4 Gigabytes de memória,
mas pode usar menos.

Todas as opções de configuração (com comentários) disponíveis no chart
podem ser visualizadas no seu
[`arquivo values.yaml`](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-demo/values.yaml),
e descrições detalhadas podem ser encontradas no
[README do chart](https://github.com/open-telemetry/opentelemetry-helm-charts/tree/main/charts/opentelemetry-demo#chart-parameters).

## Instalação

Adicione o repositório Helm do OpenTelemetry:

```shell
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
```

Para instalar o chart com o nome de release `my-otel-demo`, execute o seguinte
comando:

```sh
helm install my-otel-demo open-telemetry/opentelemetry-demo
```

Uma vez instalado, todos os serviços ficam disponíveis via o proxy Frontend
(<http://localhost:8080>) executando estes comandos:

```sh
kubectl port-forward svc/my-otel-demo-frontendproxy 8080:8080
```

Uma vez que o proxy esteja exposto, você também pode visitar os seguintes
caminhos:

| Componente             | Caminho                           |
| ---------------------- | --------------------------------- |
| Loja Web               | <http://localhost:8080>           |
| Grafana                | <http://localhost:8080/grafana>   |
| UI de Feature Flags    | <http://localhost:8080/feature>   |
| UI do Gerador de Carga | <http://localhost:8080/loadgen>   |
| UI do Jaeger           | <http://localhost:8080/jaeger/ui> |

Para que os spans da Loja Web sejam coletados, você deve expor o receptor
OTLP/HTTP do OpenTelemetry Collector:

```sh
kubectl port-forward svc/my-otel-demo-otelcol 4318:4318
```

Para mais detalhes sobre o uso da demonstração no Kubernetes, consulte
[Implantação no Kubernetes](/docs/demo/kubernetes-deployment/).
