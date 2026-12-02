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

## Carregamento e verificação

- Separe consultas por necessidade de dados e momento de uso. Dispare em paralelo as consultas visíveis que forem independentes, priorize a página e renderize cada bloco assim que estiver pronto. Agrupe dados consumidos juntos quando isso evita chamadas por linha. Na carga inicial de um bloco visível, como lista, resumo ou aba, use skeleton localizado enquanto os dados estiverem pendentes. Use feedback discreto em atualizações. Mostre zero e vazio depois da resposta bem-sucedida e deixe o erro com nova tentativa no bloco afetado.
- Respeite as metas do projeto. Quando não houver uma, use p95 de até 1 s para cada consulta interativa de lista, busca e detalhe, do início da requisição ao recebimento completo. Registre volume, ambiente, perfil de rede, cache e tamanho da amostra. Meça também o tempo da navegação, da última tecla ou do clique até o primeiro conteúdo utilizável. Para consultas de vários segundos, localize o custo entre banco, serviço, payload e dependências antes de alterar índices ou mudar timeouts.
- Verifique campos, quantidade de linhas, bytes, número e duração das chamadas e ordem de disparo. Teste um conjunto maior que uma página, mudança rápida de termos, detalhe sob demanda e falha independente do resumo. Informe o que foi medido e quais verificações ficaram pendentes por falta de acesso ao ambiente.

Consulte [exemplos de contratos e verificações](references/padroes.md) ao especificar APIs, diagnosticar lentidão ou testar uma tela alterada.
