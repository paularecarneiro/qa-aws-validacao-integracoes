# QA — Validação de Integrações AWS

Como valido integrações em nuvem AWS no meu trabalho como Analista de QA Sênior: o que observo em cada serviço, quais cenários executo e quais evidências coleto para comprovar o comportamento ponta a ponta.

Este repositório é **documentação de método**, com um fluxo fictício de exemplo. Não contém código de infraestrutura, dados, nomes ou detalhes internos de nenhum cliente.

## Sobre este projeto

No meu trabalho mais recente, validei integrações em arquitetura AWS. Não basta a API responder 200: acompanho a mensagem pela fila, o processamento e o registro final, e sempre testo o que acontece quando algo falha no meio do caminho.

## Serviços que valido

| Serviço | Papel no fluxo | O que valido |
| --- | --- | --- |
| **API Gateway** | Porta de entrada das APIs | rotas, métodos, autenticação, códigos de status, tempo de resposta, mensagens de erro |
| **Lambda** | Processamento das regras | execução correta, tratamento de erro, tempo limite, comportamento com payloads inválidos |
| **SQS** | Filas de mensagens assíncronas | envio/consumo, ordem quando aplicável, reentrega, fila de mensagens mortas (DLQ) |
| **S3** | Arquivos gerados/consumidos | existência, conteúdo, nome/padrão, permissões, integridade |
| **CloudWatch** | Logs e métricas | registros de execução, erros, alarmes, rastreabilidade por identificador da requisição |

## Conteúdo

| Documento | O que demonstra |
| --- | --- |
| [checklist-de-validacao.md](checklist-de-validacao.md) | Checklist por serviço, do que conferir em cada validação |
| [cenarios-de-teste.md](cenarios-de-teste.md) | Cenários positivos, negativos, idempotência e reprocessamento em um fluxo fictício |
| [evidencias-e-logs.md](evidencias-e-logs.md) | O que coletar como evidência e como consultar logs de forma genérica |

## Princípios da minha validação

- **Ponta a ponta:** não valido só a resposta da API; acompanho a mensagem pela fila, o processamento e o arquivo/registro final.
- **Cenários de falha são obrigatórios:** payload inválido, serviço indisponível, mensagem duplicada e reprocessamento fazem parte do plano, não são exceção.
- **Idempotência:** reenviar a mesma requisição/mensagem não pode duplicar efeito colateral (cobrança, arquivo, registro).
- **Evidência rastreável:** cada execução registrada com identificador da requisição, horários, payloads de teste e trechos de log.
- **Sem dado real:** testes sempre com massa fictícia e controlada, em ambiente de homologação.

## Autora

Paula Renata Carneiro — Analista de QA Sênior, CTFL (ISTQB), com experiência em testes de software desde 2012.
LinkedIn: https://www.linkedin.com/in/paula-renata-carneiro/
