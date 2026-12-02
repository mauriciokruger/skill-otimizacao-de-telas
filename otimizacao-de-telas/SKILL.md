---
name: otimizacao-de-telas
description: Use ao planejar, implementar ou revisar telas web que consultam dados e as APIs que as atendem, incluindo listas, tabelas, paginação, busca, autocomplete, combobox, selects, detalhes, edição, dashboards e exportação. Use também para diagnosticar carregamento lento nessas telas.
---

# Otimização de telas

Antes de propor a implementação, identifique para cada bloco os campos necessários, o evento que dispara a consulta e o que pode ser exibido enquanto ela está pendente. Preserve os contratos de outros consumidores e reutilize os mecanismos de consulta do projeto quando respeitarem estas regras.

**Em toda requisição de dados**, inclusive nas leituras auxiliares da abertura e nas respostas de gravação, limite no servidor os registros, campos e relações ao que a interface exibe ou a ação usa naquele momento. Inclua somente os identificadores e metadados necessários ao fluxo.

## Contrato de dados

- **Listas remotas.** Aplique permissões, filtros, busca e ordenação no servidor antes de paginar. Projete explicitamente os campos usados para renderizar ou operar a página, incluindo identificadores necessários. O servidor valida e limita o tamanho da página. Use 20 como padrão quando o projeto não definir outro. Use desempate por ID, reinicie página ou cursor ao mudar filtros, termo ou ordenação e retorne somente os metadados que a navegação usa. Use offset para navegação numerada e considere cursor em listas extensas ou com rolagem infinita. Opções pequenas e fixas do código podem ficar locais.
- **Buscas e seletores.** Normalize o termo e dispare a consulta após 2 caracteres úteis, ou 3 quando termos mais curtos forem amplos demais. Mostre o mínimo exigido na interface. Aplique debounce de 250 ms e limite de 20 sugestões como padrões. Valide o mínimo e imponha o limite no backend quando o projeto controla a API. Retorne ID, rótulo e o contexto visível. Cancele ou ignore respostas obsoletas, inclusive ao limpar o termo. Preserve o item selecionado e resolva seu rótulo por ID quando ele não estiver disponível.
- **Detalhe e edição.** Abra a estrutura da tela ou do modal de imediato, com skeleton dos campos enquanto os dados iniciais estiverem pendentes. Consulte o registro por ID somente na abertura, via GET ou leitura equivalente, com os campos usados no detalhe ou formulário. Consulte os dados de abas e seções opcionais quando forem exibidas. Após salvar, atualize o detalhe e as páginas ou agregados afetados. Respostas de um item anterior não devem preencher o formulário atual.
- **Totais e exportação.** Consulte totais só quando a interface os usa. Agregue no servidor sobre todo o conjunto autorizado pelos filtros, com a mesma semântica da lista. Use uma operação de exportação dedicada no servidor, disparada sob demanda, com os filtros, permissões e colunas autorizadas escolhidas pelo usuário. Percorra o conjunto filtrado em lotes e use trabalho assíncrono se o volume exigir. Preserve a navegação na tela durante a exportação.

## Carregamento e proteção do servidor

- Separe consultas por necessidade de dados e momento de uso. Dispare em paralelo as consultas visíveis independentes dentro da capacidade do serviço, priorize a página e renderize cada bloco assim que estiver pronto. Agrupe dados consumidos juntos quando isso evita chamadas por linha. Na carga inicial de um bloco visível, como lista, resumo ou aba, use skeleton localizado enquanto os dados estiverem pendentes. Use feedback discreto em atualizações. Mostre zero e vazio depois da resposta bem-sucedida e deixe o erro com nova tentativa no bloco afetado.

- Compartilhe requisições idênticas em andamento e reaproveite o cache dentro do mesmo escopo de acesso. Atualize só os dados afetados e evite uma chamada de rede ou de banco por linha. Quando precisar de consultas periódicas, escolha um intervalo compatível com a necessidade da tela e suspenda quando a seção ou a aba deixar de estar em uso. Limite as retentativas de falhas transitórias e aumente o intervalo entre elas. Para gravações, repita automaticamente apenas quando a operação puder ser repetida com segurança.
- Valide no servidor os limites de página, intervalo de datas ou lote que a consulta aceita. Limite a concorrência quando operações pesadas ou rajadas de chamadas puderem sobrecarregar o serviço. Investigue o custo de consultas lentas mesmo quando a resposta é pequena, separando o tempo de banco, serviço, transferência e dependências entre chamadas.

## Verificação antes da entrega

- **Execute o fluxo alterado antes de concluir a implementação.** Abra a aba Rede (Network) no navegador ou use uma captura equivalente. Com dados representativos, percorra a abertura da tela e as ações afetadas. Quando houver paginação, use registros suficientes para passar da primeira página. Registre o total de chamadas e bytes transferidos por fluxo. Nos GETs relevantes e nas leituras equivalentes, confira quando disparam, status, duração, tamanho e quais registros e campos vieram na resposta. Em otimizações de uma tela existente, compare com a situação anterior quando ela estiver disponível.
- Repita as ações que podem multiplicar chamadas, como digitação rápida, troca de filtros, reabertura da tela, atualização periódica e falhas transitórias. Confira que cada ação mantém a quantidade de chamadas e o volume por resposta dentro dos limites do fluxo. Simule lentidão, falhas e concorrência relevante em ambiente controlado. Corrija chamadas redundantes ou respostas excessivas e repita a medição.
- Respeite as metas do projeto. Quando não houver uma, use p95 de até 1 s para consultas interativas de lista, busca e detalhe, do início da requisição ao recebimento completo. Informe ambiente, volume, perfil de rede, cache e tamanho da amostra. Use p95 com amostra suficiente de cada tipo de consulta. Em amostras menores, registre os tempos observados e deixe a verificação do p95 pendente. Meça também o tempo até o primeiro conteúdo utilizável. Se a rede responder bem e a tela continuar lenta, examine a renderização e os recursos carregados na abertura. Registre as evidências na entrega e indique as verificações pendentes quando o ambiente impedir a medição.

Consulte [exemplos de contratos e verificações](references/padroes.md) ao especificar APIs, diagnosticar lentidão ou testar uma tela alterada.
