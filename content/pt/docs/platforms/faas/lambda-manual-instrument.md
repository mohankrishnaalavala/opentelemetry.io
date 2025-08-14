---
title: Instrumentação Manual do Lambda
weight: 11
description: Instrumente manualmente suas Lambdas com o OpenTelemetry
---

Para linguagens não cobertas no documento de instrumentação automática do
Lambda,
a comunidade não possui uma camada de instrumentação independente.

Os usuários precisarão seguir as orientações genéricas de instrumentação para
a
linguagem escolhida e adicionar a camada Lambda do Collector para enviar seus
dados.

### Adicionar o ARN da camada Lambda do OTel Collector

Consulte as [orientações da camada Lambda do Collector](../lambda-collector/)
para adicionar a camada à sua aplicação e configurar o Collector.
Recomendamos que você adicione isso primeiro.

### Instrumentar o Lambda com o OTel

Consulte as [orientações de instrumentação por linguagem](/docs/languages/)
sobre como instrumentar manualmente sua aplicação.

### Publicar sua Lambda

Publique uma nova versão da sua função Lambda para implantar as novas alterações
e a instrumentação.
