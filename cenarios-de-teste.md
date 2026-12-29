# Cenários de teste — fluxo fictício de integração AWS

> Fluxo de exemplo, criado para demonstração: um pedido é recebido por API, enfileirado, processado e gera um arquivo de confirmação. Nenhum dado real é utilizado.

## Fluxo fictício

```
Cliente → API Gateway (POST /pedidos) → Lambda de recebimento
        → SQS (fila de pedidos) → Lambda de processamento
        → S3 (arquivo de confirmação) + registro do pedido
        CloudWatch acompanha logs e métricas de todas as etapas
```

## Cenários positivos

### CT-AWS-01 — Pedido válido percorre o fluxo completo

- **Passos:** enviar `POST /pedidos` com payload válido; acompanhar fila, processamento e arquivo.
- **Esperado:** API responde 202 com identificador do pedido; mensagem é consumida da fila; arquivo de confirmação é gerado no S3 com os dados do pedido; logs de todas as etapas localizáveis pelo identificador.

### CT-AWS-02 — Arquivo de confirmação íntegro

- **Passos:** após o CT-AWS-01, baixar o arquivo gerado e conferir conteúdo.
- **Esperado:** nome no padrão combinado; itens, quantidades e total conferem com o pedido enviado; formato válido.

## Cenários negativos

### CT-AWS-03 — Payload inválido é rejeitado na entrada

- **Passos:** enviar `POST /pedidos` sem campo obrigatório e, depois, com tipo de dado errado.
- **Esperado:** API responde 400 com mensagem clara; nenhuma mensagem é publicada na fila; nenhum arquivo é gerado.

### CT-AWS-04 — Sem autenticação

- **Passos:** enviar `POST /pedidos` sem credencial.
- **Esperado:** API responde 401/403; nada é enfileirado nem processado.

### CT-AWS-05 — Pedido com item inexistente

- **Passos:** enviar pedido válido na forma, mas com item que não existe.
- **Esperado:** erro de negócio tratado e registrado; pedido não gera arquivo de confirmação; mensagem não fica presa na fila.

## Idempotência e duplicidade

### CT-AWS-06 — Mesmo pedido enviado duas vezes

- **Passos:** enviar duas vezes o mesmo `POST /pedidos` com a mesma chave de idempotência.
- **Esperado:** apenas um pedido efetivo e um arquivo de confirmação; segunda resposta indica duplicidade ou retorna o mesmo identificador, sem novo efeito colateral.

### CT-AWS-07 — Mensagem duplicada na fila

- **Passos:** simular a reentrega da mesma mensagem de pedido.
- **Esperado:** processamento reconhece a duplicidade e não gera segundo arquivo nem duplica o registro.

## Falha e reprocessamento

### CT-AWS-08 — Falha temporária no processamento

- **Passos:** provocar erro temporário na etapa de processamento (ambiente de homologação) e depois restabelecer.
- **Esperado:** mensagem é reentregue; após a recuperação, o pedido é processado uma única vez e o arquivo é gerado; logs mostram a falha e a recuperação.

### CT-AWS-09 — Mensagem que sempre falha vai para a DLQ

- **Passos:** enviar mensagem que provoca erro permanente de processamento.
- **Esperado:** após o limite de tentativas, a mensagem é movida para a fila de mensagens mortas (DLQ); alarme/registro de erro gerado; demais pedidos seguem processando normalmente.

### CT-AWS-10 — Reprocessamento manual a partir da DLQ

- **Passos:** corrigir a causa do erro e reprocessar a mensagem da DLQ.
- **Esperado:** pedido concluído uma única vez, arquivo gerado, DLQ vazia e evidência do reprocessamento registrada.

## Observabilidade

### CT-AWS-11 — Rastreabilidade pelos logs

- **Passos:** executar um pedido e buscar nos logs pelo identificador retornado pela API.
- **Esperado:** registros de recebimento, enfileiramento, processamento e geração do arquivo encontrados, em ordem, sem dados sensíveis expostos.
