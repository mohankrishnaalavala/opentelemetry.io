---
title: Chart do OpenTelemetry Operator
linkTitle: Chart do Operator
---

## Introdução

O [OpenTelemetry Operator](/docs/platforms/kubernetes/operator) é um operador do
Kubernetes que gerencia [OpenTelemetry Collectors](/docs/collector) e a
auto-instrumentação de workloads.
Uma das maneiras de instalar o OpenTelemetry Operator é através do
[Helm Chart do OpenTelemetry Operator](https://github.com/open-telemetry/opentelemetry-helm-charts/tree/main/charts/opentelemetry-operator).

Para uso detalhado do OpenTelemetry Operator, consulte a
[documentação](/docs/platforms/kubernetes/operator).

### Instalando o Chart

Para instalar o chart com o nome de release `my-opentelemetry-operator`, execute
os seguintes comandos:

```console
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm install my-opentelemetry-operator open-telemetry/opentelemetry-operator \
  --set "manager.collectorImage.repository=otel/opentelemetry-collector-k8s" \
  --set admissionWebhooks.certManager.enabled=false \
  --set admissionWebhooks.autoGenerateCert.enabled=true
```

Isso instalará um OpenTelemetry Operator com um certificado e segredo
autoassinados.

### Configuração

O `values.yaml` padrão do Helm chart do Operator está pronto para ser instalado,
mas espera que o Cert Manager já esteja presente no cluster.

No Kubernetes, para que o servidor da API se comunique com o componente webhook,
o webhook precisa de um certificado TLS que o servidor da API esteja configurado
para confiar.
Existem algumas maneiras de gerar/configurar o certificado TLS necessário:

- O método mais fácil e padrão é instalar o
  [cert-manager](https://cert-manager.io/docs/) e definir
  `admissionWebhooks.certManager.enabled` como `true`.
  Dessa forma, o cert-manager gerará um certificado autoassinado.
  Veja [instalação do cert-manager](https://cert-manager.io/docs/installation/kubernetes/)
  para mais detalhes.
- Você pode fornecer seu próprio **Issuer** configurando o valor
  `admissionWebhooks.certManager.issuerRef`. É necessário especificar o `kind`
  (Issuer ou ClusterIssuer) e o `name`.
  Esse método também requer a instalação do cert-manager.
- Você pode usar um certificado autoassinado gerado automaticamente definindo
  `admissionWebhooks.certManager.enabled` como `false` e
  `admissionWebhooks.autoGenerateCert.enabled` como `true`.
  O Helm criará um certificado autoassinado e um segredo para você.
- Você pode usar seu próprio certificado autoassinado gerado, definindo ambos
  `admissionWebhooks.certManager.enabled` e
  `admissionWebhooks.autoGenerateCert.enabled` como `false`.
  É necessário fornecer os valores para `admissionWebhooks.cert_file`,
  `admissionWebhooks.key_file` e `admissionWebhooks.ca_file`.
- Você pode carregar webhooks e certificados personalizados, desativando
  `.Values.admissionWebhooks.create` e `admissionWebhooks.certManager.enabled` e
  definindo o nome do segredo do certificado personalizado em
  `admissionWebhooks.secretName`.
- Você pode desativar completamente os webhooks, desativando
  `.Values.admissionWebhooks.create` e definindo a variável de ambiente
  `.Values.manager.env.ENABLE_WEBHOOKS` como `false`.

Todas as opções de configuração (com comentários) disponíveis no chart podem ser
visualizadas no
[arquivo values.yaml](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/main/charts/opentelemetry-operator/values.yaml).
