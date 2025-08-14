---
title: Configuração do Coletor Lambda
linkTitle: Configuração do Coletor Lambda
weight: 11
description: Adicionar e configurar a camada Lambda do Coletor na sua Lambda
cSpell:ignore: ADOT awsxray confmap
---

A comunidade OpenTelemetry oferece o Coletor em uma camada Lambda separada das
camadas de instrumentação para fornecer o máximo de flexibilidade aos usuários.
Isso é diferente da implementação atual da Distribuição AWS do OpenTelemetry
(ADOT), que agrupa a instrumentação e o Coletor juntos.

### Adicionar o ARN da camada Lambda do OTel Collector

Depois de instrumentar sua aplicação, você deve adicionar a camada Lambda do
Coletor para coletar e enviar seus dados para o backend escolhido.

Encontre a
[versão mais recente da camada do Coletor](https://github.com/open-telemetry/opentelemetry-lambda/releases)
e use seu ARN após substituir a tag `<region>` pela região em que sua Lambda
está.

Observação: As camadas Lambda são um recurso regionalizado, o que significa que
elas só podem ser usadas na região em que são publicadas. Certifique-se de usar
a camada na mesma região que suas funções Lambda. A comunidade publica camadas
em todas as regiões disponíveis.

### Configurar o OTel Collector

A configuração da camada Lambda do OTel Collector segue o padrão do
OpenTelemetry.

Por padrão, a camada Lambda do OTel Collector usa o arquivo `config.yaml`.

#### Definir a variável de ambiente para o backend preferido

Nas configurações de variáveis de ambiente da Lambda, crie uma nova variável que
contenha seu token de autorização.

#### Atualizar os exportadores padrão

No seu arquivo `config.yaml`, adicione seu(s) exportador(es) preferido(s), caso
ainda não estejam presentes. Configure seu(s) exportador(es) usando as variáveis
de ambiente que você definiu para seus tokens de acesso na etapa anterior.

**Sem uma variável de ambiente definida para seus exportadores, a configuração
padrão só suporta o envio de dados usando o exportador de depuração (`debug`).**
Aqui está a configuração padrão:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: '0.0.0.0:4317'
      http:
        endpoint: '0.0.0.0:4318'

exporters:
  # NOTE: Prior to v0.86.0 use `logging` instead of `debug`.
  debug:
    verbosity: detailed

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      exporters: [debug]
  telemetry:
    metrics:
      address: localhost:8888
```

### Publique sua Lambda

Publique uma nova versão da sua função Lambda para habilitar as alterações que
você fez.

### Configuração Avançada do OTel Collector

Consulte aqui a lista de componentes disponíveis com suporte para configuração
personalizada.
Para habilitar o modo de depuração (debug), você pode usar o arquivo de
configuração para definir o nível de log como `debug`. Veja o exemplo abaixo.

#### Escolha seu Provedor de Confmap Preferido

As Camadas Lambda do OTel oferecem suporte aos seguintes tipos de provedores de
confmap:
`file`, `env`, `yaml`, `http`, `https` e `s3`.
Para personalizar a configuração do coletor do OTel usando diferentes provedores
de confmap, consulte o
[documento de provedores Confmap da Distribuição da Amazon do OpenTelemetry](https://aws-otel.github.io/docs/components/confmap-providers#confmap-providers-supported-by-the-adot-collector)
para mais informações.

### Publicar sua Lambda

Publique uma nova versão da sua função Lambda para ativar as alterações feitas.

### Configuração Avançada do OTel Collector

Você pode encontrar a lista de componentes disponíveis para configuração
personalizada aqui. Para habilitar o modo de depuração, você pode usar o arquivo
de configuração para definir o nível de log como `debug`. Veja o exemplo abaixo.

#### Escolher seu Provedor Confmap Preferido

As camadas Lambda do OTel suportam os seguintes tipos de provedores de confmap:
`file`, `env`, `yaml`, `http`, `https` e `s3`.
Para personalizar a configuração do coletor OTel usando diferentes provedores de
confmap, consulte o documento
[provedores de Confmap da Distribuição Amazon do OpenTelemetry](https://aws-otel.github.io/docs/components/confmap-providers#confmap-providers-supported-by-the-adot-collector)
para mais informações.

#### Criar um Arquivo de Configuração Personalizado

Aqui está um exemplo de arquivo de configuração `collector.yaml` no diretório
raiz:

```yaml
# collector.yaml no diretório raiz
# Defina a variável de ambiente 'OPENTELEMETRY_COLLECTOR_CONFIG_URI' como '/var/task/collector.yaml'

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 'localhost:4317'
      http:
        endpoint: 'localhost:4318'

exporters:
  # NOTA: Antes da versão v0.86.0 use `logging` em vez de `debug`.
  debug:
  awsxray:

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [awsxray]
    metrics:
      receivers: [otlp]
      exporters: [debug]
  telemetry:
    metrics:
      address: localhost:8888
```

#### Mapear seu Arquivo de Configuração Personalizado usando Variáveis de Ambiente

Depois que sua configuração do coletor estiver definida por meio de um provedor
de confmap, crie uma variável de ambiente na sua função Lambda
`OPENTELEMETRY_COLLECTOR_CONFIG_URI` e defina o caminho da configuração em
relação ao provedor de confmap como valor.
Por exemplo, se estiver usando um provedor de confmap baseado em arquivo, defina
o valor como `/var/task/<path>/<to>/<filename>`. Isso informará à extensão onde
encontrar a configuração do coletor.

##### Configuração Personalizada do Coletor usando a CLI

Você pode definir isso pelo console da Lambda ou pela AWS CLI:

```bash
aws lambda update-function-configuration --function-name Function --environment Variables={OPENTELEMETRY_COLLECTOR_CONFIG_URI=/var/task/collector.yaml}
```

##### Definir Variáveis de Ambiente de Configuração via CloudFormation

Você também pode configurar variáveis de ambiente por meio de um template do
**CloudFormation**:

```yaml
Function:
  Type: AWS::Serverless::Function
  Properties:
    ...
    Environment:
      Variables:
        OPENTELEMETRY_COLLECTOR_CONFIG_URI: /var/task/collector.yaml
```

##### Carregar Configuração a partir de um Objeto no S3

O carregamento da configuração a partir do S3 exigirá que a função IAM anexada à
sua função inclua permissão de leitura para o bucket relevante.

```yaml
Function:
  Type: AWS::Serverless::Function
  Properties:
    ...
    Environment:
      Variables:
        OPENTELEMETRY_COLLECTOR_CONFIG_URI: s3://<bucket_name>.s3.<region>.amazonaws.com/collector_config.yaml
```
