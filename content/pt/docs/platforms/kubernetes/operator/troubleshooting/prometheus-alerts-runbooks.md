---
title: Runbooks de Alertas do Prometheus
---

## Regras do Manager

### ReconcileErrors

|             |                                                                                                                                                        |
| ----------: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Significado | O OpenTelemetry Operator não consegue concluir com sucesso a etapa de reconciliação, provavelmente devido a um OpenTelemetryCollector mal configurado. |
|     Impacto | Nenhum impacto em implantações já em execução ou novas implantações corretas.                                                                          |
| Diagnóstico | Verifique os logs do manager para entender os motivos que podem estar causando isso.                                                                   |
|   Mitigação | Descubra qual OpenTelemetryCollector está causando os erros e corrija a configuração.                                                                  |

### WorkqueueDepth

|             |                                                                                                                             |
| ----------: | --------------------------------------------------------------------------------------------------------------------------- |
| Significado | A fila de trabalho do operador é maior que 0.                                                                               |
|     Impacto | Nenhum impacto se a profundidade da fila voltar rapidamente para 0. Mais investigação é necessária se o problema persistir. |
| Diagnóstico | Verifique os logs do manager para entender os motivos que podem estar causando isso.                                        |
|   Mitigação | Isso pode ser causado por vários erros. Aja com base no que os logs estão mostrando.                                        |
