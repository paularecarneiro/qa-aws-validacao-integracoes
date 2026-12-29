# Checklist de validação — integrações AWS

Checklist que uso ao validar um fluxo integrado em AWS. Nem todo item se aplica a todo fluxo; marco o que foi verificado e registro a evidência de cada execução.

## API Gateway

- [ ] Rota e método corretos para cada operação
- [ ] Autenticação/autorização: sem credencial retorna 401/403
- [ ] Código de status correto em sucesso (200/201/202) e em erro (400/404/500)
- [ ] Corpo da resposta no contrato esperado (campos e tipos)
- [ ] Mensagem de erro clara, sem expor detalhe interno
- [ ] Tempo de resposta dentro do limite combinado
- [ ] Payload inválido (campo faltando, tipo errado) retorna 400
- [ ] Identificador da requisição presente para rastreio nos logs

## Lambda

- [ ] Executa com payload válido e produz o efeito esperado
- [ ] Trata payload inválido sem quebrar (erro registrado e resposta adequada)
- [ ] Respeita o tempo limite configurado, sem timeout em cenário normal
- [ ] Não duplica efeito colateral ao ser executada duas vezes com a mesma entrada
- [ ] Registra início, fim e erros no log, com o identificador da requisição
- [ ] Variáveis de ambiente corretas para o ambiente de homologação

## SQS

- [ ] Mensagem é publicada na fila correta após a chamada da API
- [ ] Conteúdo da mensagem confere com o esperado (campos e valores)
- [ ] Consumidor processa e remove a mensagem da fila
- [ ] Mensagem com erro é reentregue conforme a configuração
- [ ] Após o limite de tentativas, mensagem vai para a DLQ
- [ ] Mensagem duplicada não gera efeito duplicado no destino
- [ ] Fila não acumula mensagens paradas após o processamento

## S3

- [ ] Arquivo é gerado no bucket/pasta esperados
- [ ] Nome do arquivo segue o padrão combinado (incluindo identificador e data)
- [ ] Conteúdo íntegro e completo (registros, totais, formato)
- [ ] Arquivo de entrada inválido não gera arquivo de saída incorreto
- [ ] Permissões: apenas os papéis autorizados leem/escrevem
- [ ] Reprocessamento não sobrescreve arquivo válido sem registro

## CloudWatch

- [ ] Logs de cada etapa localizáveis pelo identificador da requisição
- [ ] Erros registrados com mensagem suficiente para diagnóstico
- [ ] Métricas de invocação/erro/duração coerentes com a execução
- [ ] Alarmes disparam nos cenários de falha combinados
- [ ] Nenhum dado sensível exposto nos logs

## Validação ponta a ponta

- [ ] Fluxo completo executado: entrada → fila → processamento → saída
- [ ] Tempos de cada etapa dentro do esperado
- [ ] Estado final consistente em todas as pontas (API, fila, arquivo, registro)
- [ ] Cenários de falha executados e comportamento confirmado
- [ ] Evidências coletadas e anexadas à execução (ver [evidencias-e-logs.md](evidencias-e-logs.md))
