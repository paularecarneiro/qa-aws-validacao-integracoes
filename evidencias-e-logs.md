# Evidências e logs — validação de integrações AWS

Evidência boa é a que permite a outra pessoa entender o que foi executado, o que aconteceu em cada etapa e por que o resultado foi considerado aprovado ou reprovado.

## O que coleto em cada execução

| Evidência | Por quê |
| --- | --- |
| Requisição enviada (método, rota, payload de teste) | prova a entrada exata do cenário |
| Resposta da API (status, corpo, identificador da requisição) | comprova o retorno e dá a chave de rastreio |
| Mensagem na fila (conteúdo e horário) | confirma o enfileiramento correto |
| Arquivo gerado no S3 (nome e conteúdo) | comprova a saída final íntegra |
| Trechos de log de cada etapa | mostra o caminho percorrido e eventuais erros |
| Horários de início/fim de cada etapa | valida tempos e ordem de processamento |
| Resultado esperado × obtido | fecha a conclusão do caso de teste |

## Consultas de log genéricas

Consultas de exemplo (CloudWatch Logs Insights), adaptando o grupo de logs e os campos ao ambiente. São modelos genéricos de investigação, sem dados de nenhum cliente.

**Buscar tudo de uma requisição pelo identificador:**

```
fields @timestamp, @message
| filter @message like /<id-da-requisicao>/
| sort @timestamp asc
```

**Erros recentes de uma função:**

```
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

**Execuções mais lentas:**

```
fields @timestamp, @duration
| filter @type = "REPORT"
| sort @duration desc
| limit 20
```

**Contagem de erros por hora:**

```
fields @timestamp
| filter @message like /ERROR/
| stats count(*) as erros by bin(1h)
```

## Boas práticas que sigo

- Sempre registrar o **identificador da requisição** retornado pela API — é ele que liga API, fila, processamento e arquivo.
- Usar apenas **massa de teste fictícia**; nunca dado real de cliente em evidência.
- Verificar se os logs **não expõem dados sensíveis** (senhas, tokens, dados pessoais) — se expõem, isso também é defeito.
- Anexar as evidências ao caso de teste/defeito na ferramenta do time, com data, ambiente e versão.
- Em cenário de falha, coletar também a evidência do **reprocessamento** e do estado final consistente.
