# Execução e observabilidade

Mapeie por fluxo a tela ou rotina de origem, o gatilho, o escopo de acesso, o destino, a frequência e os dados utilizados. Conte aberturas, abas simultâneas, dispositivos, assinaturas, tentativas e projetos que chamam o mesmo serviço. Comece pelos fluxos com maior carga medida e defina quanto atraso cada dado ou ação admite.

## Consultas, funções e Realtime

| Fluxo | Como limitar o trabalho |
|---|---|
| Aprovação acessada pelo gestor | Consulte a lista autorizada e paginada na abertura da tela. Carregue o detalhe quando ele abrir o registro. Depois de aprovar ou reprovar, atualize o item e os agregados afetados. Valide a permissão de cada decisão no servidor. |
| Dashboard e TV | Atualize os blocos na frequência que cada dado exige. Reaproveite consultas idênticas em andamento dentro do mesmo escopo. Suspenda polling fora de uso, preserve a atualização de uma TV que continua em exibição e faça uma atualização limitada ao retomar. |
| Conversas e status operacionais | Reaproveite a assinatura ao trocar de item dentro do escopo. Remova a assinatura ao sair ou mudar de conta. Atualize só a conversa ou o resumo afetado em vez de recarregar listas inteiras a cada evento. Ao reconectar, recupere a lacuna pelo cursor ou com uma leitura limitada. Controle a frequência de atualizações em rajadas. |
| Negócios ganhos recentes | Identifique o consumidor e sua janela de interesse. Use a data e o escopo no banco, ordenação estável e uma projeção estreita. Atualize os dados afetados após a confirmação do ganho ou com o evento correspondente. Uma consulta de contingência deve ter limite e intervalo. |
| Produtos e catálogo de checkout | Busque o checkout ativo do link e os produtos que ele exibe. Quando uma tela usa vários produtos juntos, aceite um lote limitado de IDs, aplique o escopo antes de retornar dados e preserve os contratos individuais usados por versões antigas. Valide preço, disponibilidade e permissões na confirmação da ação. |

Se um webhook ou uma gravação confirmada já representa a mudança, use esse fato para disparar o processamento ou invalidar os dados envolvidos. Faça a leitura reativa com chave e escopo claros. Reserve polling para casos em que o fluxo precisa dele e documente o prazo máximo de atualização. Se a origem só oferece consulta periódica, use o intervalo que atende ao prazo e a menor leitura útil. Um webhook externo precisa ter origem validada conforme o contrato do provedor.

Agrupe chamadas que dependem dos mesmos dados e limite concorrência, tamanho do lote, campos e intervalo de datas. Reaproveite dados de apresentação no cache por escopo quando houver uma regra de expiração ou invalidação. Calcule e valide no servidor os dados decisivos para vender, cobrar ou aprovar. Teste alterações de preço ou estoque entre exibição e confirmação. Se o preço autorizado pelo comprador tiver mudado, apresente o novo valor para confirmação antes da cobrança. Ao mudar um endpoint compartilhado, verifique clientes antigos e libere o comportamento novo conforme a compatibilidade de cada projeto. Se houver muitas chamadas `OPTIONS`, meça o preflight separadamente e confira a política de CORS antes de ajustar o seu tempo de cache. A autenticação e a autorização continuam na requisição protegida.

### Presença e leituras frequentes

Mantenha a cadência exigida pela presença. Quando várias abas compartilham a mesma sessão e o mesmo dispositivo, eleja uma responsável por enviar o sinal se o protocolo permitir. Outra aba deve assumir ao perder a responsável. Reaproveite o estado devolvido pelo sinal no painel e avise as outras abas quando ele mudar. Se a resposta só confirmar presença, reserve a leitura completa para a abertura, reconexão ou mudança que a exija.

### Projeção compacta para consumidores existentes

Quando um consumidor usa apenas parte de um contrato compartilhado, mantenha a resposta padrão e ofereça uma projeção opcional com filtros ou lotes limitados de IDs. Migre apenas os consumidores compatíveis. Se a mesma leitura chegar simultaneamente, compartilhe a operação em andamento depois da autorização e dentro da mesma chave de acesso, filtros e projeção. Limite esse reaproveitamento à execução em andamento quando a tela exigir dados recentes. Uma atualização explícita após gravar deve obter o estado posterior à mudança.

## Planejamento de operações de alto volume

Antes de implementar uma importação, exportação, reprocessamento, sincronização ou atualização em massa, estime registros por execução, volume futuro e quantas pessoas ou rotinas podem iniciar o trabalho ao mesmo tempo. Defina o tempo aceitável até a primeira resposta e até a conclusão. Estabeleça limites por rodada e de concorrência total, inclusive entre trabalhos da mesma fila.

Em uma importação, a tela pode receber uma validação inicial curta, o identificador do trabalho e o estado pendente. O worker valida e processa lotes com retomada. Mostre o progresso e os erros no escopo autorizado e libere o resultado quando estiver pronto. Se a regra de negócio exigir publicação integral, prepare uma versão temporária e só a torne ativa de forma atômica após a validação completa.

Teste com o maior volume plausível e com operações simultâneas. Acompanhe o tempo da primeira resposta, a duração dos lotes, o uso de recursos, a idade da fila e a latência das telas enquanto o worker roda. Ajuste tamanho e concorrência dos lotes a partir dessas medidas. Um único pedido de importação pode disparar muitas etapas, mas o total em execução precisa respeitar a capacidade medida do serviço.

## Filas, cadência e sincronização

1. **Selecione somente o trabalho devido.** No banco, filtre por escopo, estado, janela de atividade e horário de execução ou próxima revisão. Use ordenação estável por prioridade, vencimento e ID conforme o fluxo. Quando fizer sentido, mantenha um índice coerente com esse recorte e confirme o plano com volume representativo. Uma verificação leve evita chamar a função quando nenhum trabalho está elegível. Se o worker também faz manutenção, inclua limpezas devidas, retentativas vencidas e reservas expiradas que precisam de retomada. O worker continua responsável por reservar e revalidar o trabalho.
2. **Limite o custo de cada rodada.** Defina quantidade máxima, concorrência e duração. Se o trabalho vencer em datas diferentes ou aceitar espera, distribua as rodadas dentro da janela útil. Use cursor com retomada ou reserva atômica com prazo. Grave o progresso depois de persistir o resultado. Limite tentativas, espace falhas transitórias e dê destino observável a falhas definitivas. Proteja produtores e consumidores concorrentes com uma chave de idempotência. Se o provedor puder ter aceitado uma requisição cuja resposta se perdeu, use a chave do provedor ou reconcilie antes de reenviar. Quando a entrega seguir incerta e o provedor não oferecer idempotência, sinalize o item como pendente de reconciliação e só reenvie se confirmar que a tentativa anterior não foi aceita.
3. **Confira o efeito do agendamento.** Estime itens por rodada, rodadas úteis e vazão efetiva com retentativas. Verifique a idade da fila, o item mais próximo do vencimento e a capacidade de recuperar o atraso após uma indisponibilidade. Ao sincronizar com um provedor, reaproveite o cursor incremental e avance após persistir a página. Trate a expiração do cursor com recuperação paginada. Teste sobreposição, perda de resposta e retomada com volume representativo.
4. **Desative na origem.** Ao aposentar uma integração, mapeie schedulers, funções, webhooks, consumidores, tarefas já enfileiradas e chamadas manuais ou entre projetos. Desative os pontos dedicados autorizados em cada origem e confira se a estratégia de resposta aos webhooks remanescentes evita novas tentativas indevidas. Verifique chamadas residuais, filas e fluxos compartilhados durante uma janela posterior.

### Exemplo de cadência de check-in

Com 5.000 pendências, filtre os ingressos elegíveis dos eventos ativos dentro da janela configurada e selecione apenas os que têm uma ação devida. A automação de ausência pode preparar trabalho em lotes dentro da janela útil, inclusive de madrugada se a regra permitir, com uma janela própria para o envio. Divida o volume devido pelas rodadas úteis para estimar o lote mínimo e inclua margem para novas entradas, falhas e retentativas. Grave a próxima revisão depois de uma etapa da cadência. Um item revisado cuja regra manda revisitar amanhã volta a ser elegível amanhã. Eventos encerrados saem da revisão de ausência. Um fluxo pós-evento explícito pode ter seu próprio gatilho e prazo.

Antes do envio, confira o estado atual de check-in, a janela e a chave da etapa, para que o processamento seja interrompido se o ingresso já tiver dado entrada ou se aquela mensagem já tiver sido enviada. Ao receber o evento de check-in da plataforma de origem, persista a mudança e enfileire as boas-vindas configuradas, com deduplicação. A rotina de ausência trata ações agendadas que estejam devidas e seleciona somente os canais habilitados para o fluxo. Se a configuração prevê só o canal oficial, filtre por ele antes de enfileirar.

## Histórico e custo operacional

- **Mapeie o uso dos dados.** Verifique se o histórico alimenta uma tela, a última execução exibida, alertas, uma obrigação de auditoria ou a prova de um envio. Para campanhas, mantenha o estado de envio, a evidência necessária ao suporte e as chaves de deduplicação pelo período que o fluxo usa. Expire escritas técnicas repetitivas sem consumidor confirmado conforme a política aplicável.
- **Programe retenção com janela explícita.** Exclua registros concluídos e elegíveis em lotes pequenos, com critério de idade e chave estável. Preserve execuções em curso e o último estado exigido pelas telas. As janelas de sucessos e falhas podem ser diferentes conforme a investigação e os consumidores. Verifique a primeira limpeza, duração, quantidade removida, registros que permaneceram e impacto nas demais rotinas. Observe espaço reutilizável e disco físico depois da limpeza e trate operações de compactação como trabalho separado.
- **Atribua a carga à métrica observada.** Separe contagem de requisições, duração HTTP, CPU por execução, RAM por processo ou instância, RAM global, leituras de páginas, escrita e armazenamento. Uma espera longa pode resultar de um serviço externo ou de I/O. Se a plataforma medir RAM só no projeto inteiro, informe essa granularidade. Use o plano da consulta para investigar linhas e páginas percorridas e compare o comportamento dos índices com dados representativos. Para priorizar, ordene separadamente por volume, latência e tempo total acumulado de execução no banco. Consultas rápidas e frequentes também podem dominar o custo. Para contadores acumulados, compare deltas de janelas equivalentes e confira se houve reset.
- **Compare produção em janelas equivalentes.** Registre volume, concorrência, versão, p95 quando houver amostra suficiente e erros. Confirme as versões de frontend, API, função e banco diretamente nos destinos que mudaram. Relacione as métricas com os horários das mudanças e o padrão normal de uso. Informe qualquer parte cuja publicação ou medição esteja pendente.

## Publicação entre banco, API e clientes

Aplique primeiro a mudança compatível no banco. Se o gateway mantiver um cache de esquema, acione a recarga pelo mecanismo previsto e teste a nova assinatura pelo endpoint real com uma leitura sem efeitos e a identidade adequada. Só ative a API ou o frontend dependente depois que essa leitura estiver disponível. Confirme respostas consecutivas quando o gateway puder alternar entre réplicas com caches diferentes e limite a espera. Se a assinatura continuar indisponível, mantenha a versão compatível enquanto investiga.

No PostgREST, `PGRST202` indica que a função ou assinatura solicitada está indisponível no cache. Confira nome, argumentos e propagação. Se houver contingência temporária, acione-a apenas para essa falha de descoberta e preserve o recorte e as permissões. Valide o caminho antigo durante a transição e teste o novo depois do deploy. [Códigos de erro do PostgREST](https://docs.postgrest.org/en/stable/references/errors.html#group-2-schema-cache)

## Cenários antes de publicar

| Teste | Evidência esperada |
|---|---|
| Abrir, limpar e enviar uma busca sem critério | Zero chamadas de busca no navegador. Ao chamar a API diretamente com entrada vazia, nenhum acesso à tabela. |
| Abrir tela e voltar depois de desconectar o Realtime | Uma assinatura por escopo em uso e recuperação limitada da lacuna, com o estado final correto. |
| Manter cinco abas conectadas e fechar a responsável pela presença | Uma aba envia por sessão e dispositivo, conforme o contrato. Outra assume sem perder a presença. Confirmações com estado igual não recarregam o painel. |
| Aplicar uma migration enquanto a API ainda vê o esquema anterior | Leitura de verificação segura falha enquanto a assinatura nova estiver indisponível. O consumidor dependente só é ativado depois da resposta esperada no gateway. |
| Rodar com fila vazia, fila cheia e dois workers | Nenhum efeito externo com fila vazia. Limites de lote e concorrência respeitados. A rodada seguinte retoma o ponto correto e só um efeito ocorre por chave. |
| Registrar um check-in antes de enviar a cadência | A elegibilidade é reavaliada e o envio de ausência é cancelado. O evento recebido agenda as boas-vindas quando configuradas. |
| Limpar histórico ou desativar uma integração | Histórico consumido e rotinas compartilhadas seguem utilizáveis. Logs e métricas mostram a limpeza dentro do limite ou a ausência de execuções do fluxo desativado. |

Simule cobranças e envios em ambiente controlado. Em produção, confirme o funcionamento pelo estado e pelos logs de execuções naturais. Registre em qual etapa uma execução parou. Um trabalho aceito pela fila e um envio confirmado pelo provedor são estados distintos.
