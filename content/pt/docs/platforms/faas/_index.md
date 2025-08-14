---
title: Funções como Serviço
linkTitle: FaaS
description: >-
  O OpenTelemetry oferece suporte a vários métodos de monitoramento de
  Função-como-Serviço fornecidos por diferentes provedores de nuvem
redirects: [{ from: /docs/faas/*, to: ':splat' }] # cSpell:disable-line
---

Funções como Serviço (FaaS) são uma importante plataforma de computação
serverless para [aplicativos nativos em nuvem]. No entanto, particularidades das
plataformas geralmente significam que essas aplicações têm orientações e
requisitos de monitoramento um pouco diferentes em relação a aplicações que
rodam no Kubernetes ou em Máquinas Virtuais.

O escopo inicial de fornecedores da documentação FaaS abrange a Microsoft Azure,
o Google Cloud Platform (GCP) e a Amazon Web Services (AWS). As funções da AWS
também são conhecidas como Lambda.

### Recursos da Comunidade

A comunidade do OpenTelemetry atualmente fornece camadas Lambda pré-construídas
capazes de instrumentar automaticamente sua aplicação, bem como a opção de uma
camada Lambda de Collector independente que pode ser usada ao instrumentar
aplicações manual ou automaticamente.

O status de lançamento pode ser acompanhado no
[repositório OpenTelemetry-Lambda](https://github.com/open-telemetry/opentelemetry-lambda).

[aplicativos nativos em nuvem]: https://glossary.cncf.io/cloud-native-apps/
