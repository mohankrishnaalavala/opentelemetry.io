---
title: Auto-Instrumentação Lambda
weight: 11
description: Instrumente automaticamente suas Lambdas com o OpenTelemetry
cSpell:ignore: Corretto
---

A comunidade do OpenTelemetry fornece camadas Lambda de instrumentação
independentes para as seguintes linguagens:

- Java
- JavaScript
- Python
- Ruby

Essas camadas podem ser adicionadas à sua Lambda usando o portal da AWS para
instrumentar automaticamente sua aplicação. Essas camadas não incluem o
Collector, que é uma adição necessária, a menos que você configure uma instância
externa do Collector para enviar seus dados.

### Adicionar o ARN da camada Lambda do OTel Collector

Consulte a [orientação da camada Lambda do Collector](../lambda-collector/) para
adicionar a camada à sua aplicação e configurar o Collector. Recomendamos que
você adicione isso primeiro.

### Requisitos por Linguagem

{{< tabpane text=true >}} {{% tab Java %}}

A camada Lambda oferece suporte aos runtimes Java 8, 11 e 17 (Corretto) da
Lambda. Para mais informações sobre versões de Java suportadas, consulte a
[documentação do OpenTelemetry Java](/docs/languages/java/).

**Observação:** O agente de auto-instrumentação Java está na camada Lambda — a
instrumentação automática tem um impacto considerável no tempo de inicialização
na AWS Lambda, e geralmente é necessário usá-la junto com concorrência
provisionada (_provisioned concurrency_) e requisições de aquecimento (_warmup
requests_) para atender requisições de produção sem causar _timeouts_ nas
requisições iniciais enquanto é inicializado.

Por padrão, o agente Java do OTel na camada tentará auto-instrumentar todo o
código da sua aplicação. Isso pode ter um impacto negativo no tempo de
inicialização (_cold start_) da Lambda.

Recomendamos habilitar a auto-instrumentação apenas para as
bibliotecas/frameworks usados pela sua aplicação.

Para habilitar apenas instrumentações específicas, você pode usar as seguintes
variáveis de ambiente:

- `OTEL_INSTRUMENTATION_COMMON_DEFAULT_ENABLED`: quando definida como false,
  desabilita a auto-instrumentação na camada, exigindo que cada instrumentação
  seja habilitada individualmente.
- `OTEL_INSTRUMENTATION_<NAME>_ENABLED`: defina como true para habilitar a
  auto-instrumentação para uma biblioteca ou framework específico. Substitua
  `<NAME>` pela instrumentação que deseja habilitar. Para a lista de
  instrumentações disponíveis, consulte [Suprimindo instrumentações específicas
  do agente][1].

  [1]:
    /docs/zero-code/java/agent/disable/#suppressing-specific-agent-instrumentation

Por exemplo, para habilitar apenas a auto-instrumentação para Lambda e AWS SDK,
defina as seguintes variáveis de ambiente:

```sh
OTEL_INSTRUMENTATION_COMMON_DEFAULT_ENABLED=false
OTEL_INSTRUMENTATION_AWS_LAMBDA_ENABLED=true
OTEL_INSTRUMENTATION_AWS_SDK_ENABLED=true
```

{{% /tab %}} {{% tab JavaScript %}}

A camada Lambda oferece suporte aos runtimes Lambda do Node.js v18+. Para mais
informações sobre as versões suportadas de JavaScript e Node.js, consulte a
[documentação do OpenTelemetry JavaScript](https://github.com/open-telemetry/opentelemetry-js).

{{% /tab %}} {{% tab Python %}}

A camada Lambda oferece suporte aos runtimes Lambda do Python 3.9+. Para mais
informações sobre as versões suportadas de Python, consulte a
[documentação do OpenTelemetry Python](https://github.com/open-telemetry/opentelemetry-python/blob/main/README.md#supported-runtimes)
e o pacote no [PyPi](https://pypi.org/project/opentelemetry-api/).

{{% /tab %}} {{% tab Ruby %}}

A camada Lambda oferece suporte aos runtimes Lambda do Ruby 3.2 e 3.3. Para mais
informações sobre as versões suportadas do SDK e da API do OpenTelemetry Ruby,
consulte a
[documentação do OpenTelemetry Ruby](https://github.com/open-telemetry/opentelemetry-ruby/blob/main/README.md#compatibility)
e o pacote no [RubyGem](https://rubygems.org/search?query=opentelemetry).

{{% /tab %}} {{< /tabpane >}}

### Configurar `AWS_LAMBDA_EXEC_WRAPPER`

Altere o ponto de entrada da sua aplicação definindo
`AWS_LAMBDA_EXEC_WRAPPER=/opt/otel-handler` para Node.js, Java, Ruby ou Python.
Este script _wrapper_ invoca sua aplicação Lambda com a instrumentação
automática aplicada.

### Adicionar o ARN da Camada Lambda de Instrumentação

Para habilitar a auto-instrumentação do OTel na sua função Lambda, você precisa
adicionar e configurar as camadas de instrumentação e do Collector e, em
seguida, habilitar o _tracing_.

1. Abra a função Lambda que deseja instrumentar no console da AWS.
2. Na seção **Layers** em **Designer**, escolha **Add a layer**.
3. Em **specify an ARN**, cole o ARN da camada e depois clique em **Add**.

Encontre a
[versão mais recente da camada de instrumentação](https://github.com/open-telemetry/opentelemetry-lambda/releases)
para sua linguagem e use o seu ARN após alterar a tag `<region>` para a região
em que sua Lambda está.

**Observação:** As camadas Lambda são um recurso regionalizado, o que significa
que só podem ser usadas na região em que são publicadas. Certifique-se de usar a
camada na mesma região que suas funções Lambda. A comunidade publica camadas em
todas as regiões disponíveis.

### Configurar seus Exportadores do SDK

Os exportadores padrão usados pelas camadas Lambda funcionarão sem alterações se
houver um Collector incorporado com receptores gRPC / HTTP. As variáveis de
ambiente não precisam ser atualizadas. No entanto, existem diferentes níveis de
suporte a protocolos e valores padrão por linguagem, que estão documentados
abaixo.

{{< tabpane text=true >}} {{% tab Java %}}

`OTEL_EXPORTER_OTLP_PROTOCOL=grpc` suporta: `grpc`, `http/protobuf` e
`http/json`
`OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317`

{{% /tab %}} {{% tab JavaScript %}}

A variável de ambiente `OTEL_EXPORTER_OTLP_PROTOCOL` não é suportada.
O exportador com código fixo usa o protocolo `http/protobuf`
`OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318`

{{% /tab %}} {{% tab Python %}}

`OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` suporta: `http/protobuf` e
`http/json`
`OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318`

{{% /tab %}} {{% tab Ruby %}}

`OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` suporta: `http/protobuf`
`OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318`

{{% /tab %}} {{< /tabpane >}}

### Publicar sua Lambda

Publique uma nova versão da sua Lambda para implantar as novas alterações e a
instrumentação.
