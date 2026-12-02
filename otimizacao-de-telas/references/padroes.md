# Contratos e verificações com dados fictícios

Reutilize a API e a biblioteca de consultas do projeto. Os caminhos abaixo ilustram os contratos. Autorize cada consulta no servidor e preserve o escopo da organização e do usuário também nas chaves de cache, nos detalhes e nos arquivos exportados.

## Tarefas e resumo

Uma equipe tem 1.200 tarefas. A URL da tela usa páginas numeradas. Os registros mostram título, situação e responsável.

```http
GET /tarefas?equipe=7&situacao=aberta&pagina=1&limite=20
GET /tarefas/resumo?equipe=7&situacao=aberta
```

A consulta de lista aplica permissões e filtros, ordena por data e ID e limita no servidor. Projeta `id`, `titulo`, `situacao`, `responsavelId` e `responsavelNome`. A resposta contém até 20 linhas e a indicação da próxima página. Se a interface exibir o total de páginas, use a contagem filtrada do resumo. Para rolagem infinita ou acesso a páginas profundas, considere um cursor que inclua a chave de ordenação e o ID.

O resumo devolve apenas os agregados, calculados sobre todos os registros filtrados. Se levar oito segundos ou falhar, o grid já pode ser usado. Ao paginar a lista, reaproveite o resumo para o mesmo escopo e filtros.

Para decidir se exibe a ação Criar na abertura, reaproveite a indicação da sessão quando disponível. A autorização da gravação continua no servidor. Busque as opções de quadros e responsáveis quando o respectivo controle for usado, com apenas os dados necessários para cada opção. Se a tela só atualiza ID e situação após salvar, limite a resposta da gravação a esses campos, preservando os contratos compartilhados.

## Seletor e detalhe

```http
GET /pessoas/opcoes?q=ana&limite=20
GET /pessoas/42/opcao
GET /tarefas/59/edicao
GET /tarefas/59/historico?limite=20
```

O seletor recebe pares como `{"id":42,"rotulo":"Ana Ribeiro"}`. Com o mínimo padrão de dois caracteres, `a` mantém a instrução de digitação, `an` pode iniciar uma consulta após o debounce e apenas a resposta do termo ativo atualiza a lista. Se o nome da pessoa selecionada já veio com a tarefa, reutilize-o. Caso contrário, resolva esse rótulo pelo ID.

Ao clicar em **Editar**, mostre o modal com skeleton dos campos. Consulte somente o registro selecionado, preserve o rascunho ao trocar de aba e consulte o histórico paginado quando a aba correspondente for aberta. Se o usuário abrir outro registro durante o carregamento, descarte a primeira resposta. Depois de salvar, atualize o detalhe e invalide os resultados afetados por alterações de situação ou responsável.

## Exportação

**Exportar CSV** envia os filtros ativos e a seleção de colunas à operação dedicada `POST /tarefas/exportacoes`. A exportação valida ambas as entradas e itera em lotes com ordenação estável, mantendo a projeção limitada às colunas pedidas e às chaves internas necessárias para percorrer os registros. Para arquivos grandes, retorne um identificador de trabalho e permita consultar o andamento e acessar o arquivo dentro do escopo autorizado. O CSV inclui todos os resultados filtrados, independentemente da página em que a ação começou.

## Evidências no navegador

Abra a aba **Rede** e capture o primeiro carregamento, a troca de filtros, a digitação, a abertura do modal e a exportação. Registre o número de requisições, linhas, campos e bytes, junto com o tempo até o conteúdo aparecer. Identifique ambiente, volume, amostra e cache ao comparar execuções ou perfis de rede.

| Cenário | Evidência esperada |
|---|---|
| Abrir e navegar na tabela com 1.200 tarefas | Até 20 linhas por resposta no exemplo. Registros sem lacunas ou duplicatas em páginas consecutivas de uma base estável. Nenhum detalhe ou aba secundária na carga inicial. |
| Atrasar ou provocar falha no resumo | Lista utilizável antes do resumo. Skeleton, erro com nova tentativa e zero verdadeiro aparecem em seus estados correspondentes. |
| Digitar abaixo do mínimo e inverter a ordem das respostas | Termo curto não gera consulta. O termo atual vence e o rótulo selecionado permanece disponível. |
| Abrir, fechar e trocar de item durante o carregamento | Modal imediato. Consulta por ID iniciada na abertura. Campos preenchidos com os dados do item atual. Histórico consultado ao abrir a aba. |
| Exportar da segunda página com filtros e colunas definidas | Exportação cobre a quantidade esperada em todo o conjunto filtrado. Cabeçalhos e permissões correspondem à seleção e à sessão. A tabela continua utilizável. |

Quando houver lentidão, compare tempos de espera no navegador e no serviço. Inspecione o plano da consulta com dados representativos em ambiente de teste para verificar se os índices existentes atendem aos filtros e à ordenação usados. Investigue chamadas sequenciais que aumentem o tempo percebido mesmo quando cada chamada está dentro da meta.
