---
title: Escalonamento Horizontal de Pods
description:
  Configure o Escalonamento Horizontal de Pods com seu OpenTelemetry Collector
cSpell:ignore: autoscaler mebibyte mebibytes statefulset
---

Os coletores gerenciados pelo OpenTelemetry Operator possuem suporte integrado
para
[escalonamento horizontal de pods (HPA)](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/).
O HPA aumenta ou diminui o número de réplicas (cópias) dos seus pods do
Kubernetes, com base em um conjunto de métricas. Essas métricas geralmente são o
consumo de CPU e/ou memória.

Ter o OpenTelemetry Operator gerenciando a funcionalidade de HPA para o
Collector significa que você não precisa criar um recurso
`HorizontalPodAutoscaler` separado no Kubernetes para escalar automaticamente
seu Collector.

Como o HPA se aplica apenas a `StatefulSets` e `Deployments` no Kubernetes,
certifique-se de que o `spec.mode` do seu Collector seja `deployment` ou
`statefulset`.

{{% alert title="Nota" %}} O HPA requer que um
[Metrics Server](https://github.com/kubernetes-sigs/metrics-server) esteja em
execução no seu cluster Kubernetes.

- Clusters Kubernetes gerenciados como
  [GKE (Google)](https://cloud.google.com/kubernetes-engine?hl=pt-br) e
  [AKS (Microsoft Azure)](https://azure.microsoft.com/pt-br/products/kubernetes-service)
  instalam um Metrics Server automaticamente como parte do provisionamento do
  cluster.
- [EKS (AWS) não vem com um Metrics Server instalado por padrão](https://docs.aws.amazon.com/eks/latest/userguide/metrics-server.html).
- Clusters Kubernetes não gerenciados e clusters locais de desktop (por exemplo,
  [MiniKube](https://minikube.sigs.k8s.io/docs/),
  [KinD](https://kind.sigs.k8s.io/), [k0s](https://k0sproject.io)) exigem
  instalação manual do Metrics Server.

Consulte a documentação do seu provedor de nuvem para verificar se o cluster
Kubernetes gerenciado já vem com um Metrics Server pré-instalado. {{% /alert %}}

Para configurar o HPA, você deve primeiro definir as solicitações e limites de
recursos adicionando uma configuração `spec.resources` ao seu YAML do
`OpenTelemetryCollector`:

```yaml
resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 100m
    memory: 64Mi
```

{{% alert title="Nota" %}} Seus próprios valores podem variar. {{% /alert %}}

A configuração `limits` especifica os valores máximos de memória e CPU.
Neste caso, esses limites são 100 millicores (0,1 núcleo) de CPU e 128Mi
(mebibytes,
onde 1 mebibyte == 1024 kilobytes) de RAM.

A configuração `requests` especifica a quantidade mínima garantida de
recursos alocados para o contêiner. Neste caso, a alocação mínima é de
100 millicores de CPU e 64 mebibytes de RAM.

Em seguida, você configura as regras de escalonamento automático adicionando
uma configuração `spec.autoscaler` ao YAML do `OpenTelemetryCollector`:

```yaml
autoscaler:
  minReplicas: 1
  maxReplicas: 2
  targetCPUUtilization: 50
  targetMemoryUtilization: 60
```

{{% alert title="Nota" %}} Seus próprios valores podem variar. {{% /alert %}}

Juntando tudo, o início do YAML do `OpenTelemetryCollector` deve
se parecer com algo assim:

```yaml
apiVersion: opentelemetry.io/v1beta1
kind: OpenTelemetryCollector
metadata:
  name: otelcol
  namespace: opentelemetry
spec:
  mode: statefulset
  image:
    otel/opentelemetry-collector-contrib:{{% version-from-registry
    collector-processor-batch %}}
  serviceAccount: otelcontribcol
  autoscaler:
    minReplicas: 1
    maxReplicas: 2
    targetCPUUtilization: 50
    targetMemoryUtilization: 60
  resources:
    limits:
      cpu: 100m
      memory: 128Mi
    requests:
      cpu: 100m
      memory: 64Mi
```

Depois que o `OpenTelemetryCollector` for implantado no Kubernetes com o HPA
habilitado,
o Operador cria um recurso `HorizontalPodAutoscaler` para o seu Collector no
Kubernetes.
Você pode verificar isso executando:

`kubectl get hpa -n <seu_namespace>`

Se tudo tiver funcionado como esperado, aqui está como a saída do comando deverá
se parecer:

```nocode
NAME                REFERENCE                        TARGETS                         MINPODS   MAXPODS   REPLICAS   AGE
otelcol-collector   OpenTelemetryCollector/otelcol   memory: 68%/60%, cpu: 37%/50%   1         3         2          77s
```

Para obter informações mais detalhadas, você pode descrever o seu recurso HPA
executando:

`kubectl describe hpa <your_collector_name> -n <your_namespace>`

Se tudo tiver funcionado como esperado, aqui está como a saída do comando deverá
se parecer:

```nocode
Name:                                                     otelcol-collector
Namespace:                                                opentelemetry
Labels:                                                   app.kubernetes.io/benchmark-test=otelcol-contrib
                                                          app.kubernetes.io/component=opentelemetry-collector
                                                          app.kubernetes.io/destination=dynatrace
                                                          app.kubernetes.io/instance=opentelemetry.otelcol
                                                          app.kubernetes.io/managed-by=opentelemetry-operator
                                                          app.kubernetes.io/name=otelcol-collector
                                                          app.kubernetes.io/part-of=opentelemetry
                                                          app.kubernetes.io/version=0.126.0
Annotations:                                              <none>
CreationTimestamp:                                        Mon, 02 Jun 2025 17:23:52 +0000
Reference:                                                OpenTelemetryCollector/otelcol
Metrics:                                                  ( current / target )
  resource memory on pods  (as a percentage of request):  71% (95779498666m) / 60%
  resource cpu on pods  (as a percentage of request):     12% (12m) / 50%
Min replicas:                                             1
Max replicas:                                             3
OpenTelemetryCollector pods:                              3 current / 3 desired
Conditions:
  Type            Status  Reason            Message
  ----            ------  ------            -------
  AbleToScale     True    ReadyForNewScale  recommended size matches current size
  ScalingActive   True    ValidMetricFound  the HPA was able to successfully calculate a replica count from memory resource utilization (percentage of request)
  ScalingLimited  True    TooManyReplicas   the desired replica count is more than the maximum replica count
Events:
  Type     Reason                   Age                  From                       Message
  ----     ------                   ----                 ----                       -------
  Warning  FailedGetResourceMetric  2m (x4 over 2m29s)   horizontal-pod-autoscaler  unable to get metric memory: no metrics returned from resource metrics API
  Warning  FailedGetResourceMetric  89s (x7 over 2m29s)  horizontal-pod-autoscaler  No recommendation
  Normal   SuccessfulRescale        89s                  horizontal-pod-autoscaler  New size: 2; reason: memory resource utilization (percentage of request) above target
  Normal   SuccessfulRescale        59s                  horizontal-pod-autoscaler  New size: 3; reason: memory resource utilization (percentage of request) above target
```
