# Contratos e verificações com dados fictícios

Reutilize a API e a biblioteca de consultas do projeto. Os caminhos abaixo ilustram os contratos. Autorize cada consulta no servidor e preserve o escopo da organização e do usuário também nas chaves de cache, nos detalhes e nos arquivos exportados.

## Busca ampla e histórico pessoal

Em um acervo com milhões de documentos, `GET /documentos/busca?q=relatorio&ordem=recentes&limite=10` pode mostrar até 10 documentos recentes que correspondem ao termo e que o usuário pode acessar. Filtre na fonte, ordene pela data relevante e pelo ID e limite a consulta. Ofereça próxima página por cursor ou filtros por período e categoria. Para buscas por código, preserve a correspondência exata. Um termo amplo pode ser válido sem contagem total dos resultados.

Confira o plano com termos comuns e volume representativo. Um `LIMIT 10` pode limitar apenas o retorno se a fonte ainda tiver que ler ou ordenar milhões de registros. Ajuste os índices ou a estratégia ao termo, ao escopo e à ordenação usados. Se o produto precisar limitar o escopo para atender ao prazo, deixe a ação de refinar clara antes de disparar a consulta cara.

Na validação da busca, trate campos omitidos, espaços e o valor padrão de filtro «Todos» como ausência de critério. Ao abrir a busca vazia, o componente pode mostrar até 10 buscas do próprio usuário, se oferecer histórico. Use memória local isolada por sessão ou uma leitura própria, como `GET /me/historico-de-busca?recurso=documentos&limite=10`, quando o painel de histórico estiver visível. Sempre limite por usuário e organização. Se o histórico apontar para um item, o acesso ao abrir ou exibir o item depende da permissão atual. Ao selecionar um termo do histórico, faça uma busca normal com o critério preenchido.

## Buscas complementares e cancelamento

- **Um pedido por intenção.** Use o termo normalizado e estabilizado como parte da chave. Se o usuário antecipar a consulta automática com Enter ou com o botão Buscar, cancele o temporizador ou compartilhe a leitura idêntica em andamento. Não consulte seletores fechados, categorias desmarcadas ou recursos sem empresa elegível. Distinga a seleção vazia de “Todas as empresas autorizadas”.
- **Ordem das fontes.** Se um código exato tiver prioridade exclusiva, resolva-o antes da busca parcial. Quando a primeira fonte tiver prioridade e preencher as cinco vagas da prévia, encerre. Se trouxer quatro, procure só o complemento, exclua os IDs já obtidos e carregue no máximo o registro adicional. Quando fontes puderem intercalar resultados, aplique a ordenação global antes do corte e preserve a paginação. Só interrompa cedo se o contrato garantir a equivalência.
- **Vazio, erro e cancelamento.** Uma resposta de sucesso vazia é conclusiva para aquela fonte. Diferencie outra fonte prevista no contrato de uma rota alternativa para falha técnica. Nunca amplie permissões ou filtros em caso de vazio, acesso negado, sobrecarga ou cancelamento. Propague o sinal até o cliente HTTP. Confira a validade da operação antes de buscar vínculos, consultar uma fonte externa ou atualizar o cache. Ao compartilhar uma leitura, cancele o transporte quando o último consumidor sair.
- **Catálogos pequenos.** Pode-se pesquisar localmente nas opções já recebidas se houver confirmação de que o catálogo autorizado está completo, válido e a comparação é equivalente. Se faltar uma página ou houver dúvida, busque na fonte. Confira se um item além da primeira página é encontrado. Um limite arbitrário seguido de filtro local pode esconder correspondências.

## Contatos e busca paginada

Uma tabela de contatos exibe nome, e-mail e telefone. O ID é necessário para abrir a edição ou pedir a exclusão. A consulta seleciona exatamente essas quatro colunas. Uma linha de exemplo tem este formato.

```json
{"id":42,"nome":"Ana Ribeiro","email":"ana@example.invalid","telefone":"+55 00 00000-0000"}
```

```http
GET /contatos?limite=20
GET /contatos/busca?q=ABC&limite=20
GET /contatos/busca?q=ABC&limite=20&cursor=cursor-recebido
GET /contatos/42/edicao
```

Se `ABC` tiver 50 mil resultados, envie só os 20 da página com o cursor de continuação, quando houver. A consulta lê a página na fonte com permissões, filtro de busca e ordenação estável por nome e ID. A API valida o cursor para os filtros e a ordenação atuais e aplica seu próprio limite mesmo quando o cliente solicita 50 mil itens. Um registro extra na consulta pode indicar se há próxima página. Use contagem completa só quando a navegação ou outro elemento realmente a exibir. Confira o custo com termos frequentes e páginas profundas. Uma resposta pequena por si só pode esconder uma consulta cara.

Endereço e observações só são buscados no detalhe quando a pessoa abre a edição e o formulário precisa deles. A solicitação de exclusão usa o ID e valida a permissão no servidor. Abertura da tabela, navegação e busca reutilizam a projeção de quatro campos.

## Tarefas e resumo

Uma equipe tem 1.200 tarefas. A URL da tela usa páginas numeradas. Os registros mostram título, situação e responsável.

```http
GET /tarefas?equipe=7&situacao=aberta&pagina=1&limite=20
GET /tarefas/resumo?equipe=7&situacao=aberta
```

A consulta de lista aplica permissões e filtros, ordena por data e ID e limita no servidor. Projeta `id`, `titulo`, `situacao`, `responsavelId` e `responsavelNome`. A resposta contém até 20 linhas e a indicação da próxima página. Se a interface exibir o total de páginas, use a contagem filtrada do resumo. Para rolagem infinita ou acesso a páginas profundas, considere um cursor que inclua a chave de ordenação e o ID.

O resumo devolve apenas os agregados, calculados sobre todos os registros filtrados. Se levar oito segundos ou falhar, o grid já pode ser usado. Ao paginar a lista, reaproveite o resumo para o mesmo escopo e filtros.

Para decidir se exibe a ação Criar na abertura, reaproveite a indicação da sessão quando disponível. A autorização da gravação continua no servidor. Busque as opções de quadros e responsáveis quando o respectivo controle for usado, com apenas os dados necessários para cada opção. Se a tela só atualiza ID e situação após salvar, limite a resposta da gravação a esses campos, preservando os contratos compartilhados.

## Painéis e composição de um total

Para um gráfico mensal por categoria, agregue no servidor só os valores, quantidades e dimensões exibidos. Não envie os lançamentos de todos os meses nem uma segunda cópia para calcular saldos. Ao clicar em uma barra, consulte a composição paginada daquela categoria e período com as mesmas regras de acesso, classificação, fuso e cálculo. Reaproveite séries já calculadas e adie o detalhamento por conta até a expansão.

Compare a soma do detalhe completo com o indicador em dados estáveis. Inclua mais registros que o limite de uma resposta, um período sem dados e duas empresas com acesso distinto. Um teto de linhas aplicado antes da soma pode produzir um valor plausível e errado.

## Relações da página

Em um quadro paginado, selecione os IDs da página depois de aplicar permissões, filtros e ordenação. Use esses IDs para buscar em lote os responsáveis e valores exibidos. Conte comentários, anexos e subtarefas no banco quando o cartão só exibir contadores. Consulte os registros dessas coleções ao expandir o item ou abrir a aba correspondente.

Se a autorização de leitura for definida por quadro, reaproveite a decisão entre itens daquele quadro. Vínculos para outros quadros e operações com regra por item continuam sujeitos às respectivas permissões. Separe os contadores por cartão dos totais do painel, que abrangem o conjunto filtrado. Compare uma consulta agregada com leituras em lote usando páginas representativas e confira contagens, payload, plano SQL e tempo HTTP.

## Lista financeira com totais e detalhe

Em uma tela de parcelas, a abertura lê o contexto da empresa ativa e solicita a primeira página. A consulta filtra as empresas autorizadas e o período. Se a tela filtra ou ordena pelo vencimento efetivo, a consulta aplica o calendário a tempo de determinar as chaves corretas da página. Pode calcular o ajuste uma vez por empresa e data quando a regra depender só desse par. Uma indicação de boleto usada apenas para exibição é carregada em lote para os IDs da página. Se o usuário filtrar por boleto, aplique a regra de existência antes de paginar.

Os totais leem os valores e as regras de saldo e situação de todas as parcelas filtradas. Quando página e totais forem pesados juntos, entregue a página primeiro. Ao avançar a lista com os mesmos filtros, reaproveite os totais. Um contador de vencidas agrega a condição correspondente sem montar os detalhes das parcelas. O formulário consulta uma parcela ao abrir, e o histórico e os documentos são lidos nas abas que os exibem.

Confira página inicial e seguinte, ausência de resultados, empate de ordenação, virada de período, baixa parcial e estorno. Inclua parcelas de origens diferentes e uma empresa sem acesso. Compare IDs, ordem, multiplicidade, valores e totais. Repita abertura, busca e detalhe na mesma conexão de teste e confira o custo conforme o [roteiro de memória por conexão](execucao-e-observabilidade.md#consultas-de-alto-volume-e-memória-por-conexão).

## Seletor e detalhe

```http
GET /pessoas/opcoes?q=ana&limite=20
GET /pessoas/42/opcao
GET /tarefas/59/edicao
GET /tarefas/59/historico?limite=20
```

O seletor recebe pares como `{"id":42,"rotulo":"Ana Ribeiro"}`. Com o mínimo padrão de dois caracteres, `a` mantém a instrução de digitação e `an` pode iniciar uma consulta após o debounce. Mostre o [skeleton das opções](carregamento.md) e anuncie a busca do termo ativo. Ao fechar, cancele ou descarte o pedido. Se o nome da pessoa selecionada já veio com a tarefa, reutilize-o. Caso contrário, resolva esse rótulo pelo ID. Se as opções forem agrupadas por categoria, use o rótulo de categoria já projetado na opção quando disponível. Quando a seleção precisar preencher outros campos do formulário, consulte-os pelo ID escolhido.

Abra o seletor sem disparar busca. Se a pessoa apagar o termo, digitar só espaços ou pressionar Enter sem outro critério válido, limpe as sugestões e descarte resultados que chegarem depois. A captura de rede deve mostrar zero chamadas de busca. Teste também uma chamada direta ao endpoint sem critério. O servidor deve validar a entrada antes de consultar a tabela. Se o produto oferecer navegação inicial, dê a ela uma operação com escopo e página definidos.

Ao clicar em **Editar**, mostre o modal com skeleton dos campos. Consulte somente o registro selecionado, preserve o rascunho ao trocar de aba e consulte o histórico paginado quando a aba correspondente for aberta. Se o usuário abrir outro registro durante o carregamento, descarte a primeira resposta. Depois de salvar, atualize o detalhe e invalide os resultados afetados por alterações de situação ou responsável.

## Depois de salvar

Ao cadastrar um cliente dentro de um pedido, use o ID e o rótulo confirmados e marque o catálogo afetado para atualização no próximo uso. A lista de pedidos ainda não mudou. Ao salvar o pedido, confira se a resposta autorizada permite atualizar a linha e os indicadores. Se a edição mudar a posição, o filtro ou o total sem dados suficientes para recompor a página, consulte a parte afetada uma vez.

Defina quem atualiza cada bloco após a confirmação. Verifique se a biblioteca de dados já invalida a consulta antes de somar uma releitura explícita e uma atualização por evento. Descarte ou separe leituras iniciadas antes da gravação para impedir que sobrescrevam o estado confirmado. Se a página já confirmar todos os IDs necessários, dispense a segunda leitura. Se estiver parcial ou indisponível, confirme apenas os IDs pendentes com limite e autorização.

## Selecionar todos os resultados

Diferencie “Selecionar esta página” de “Selecionar todos os resultados do filtro”. No segundo caso, represente a seleção pelo filtro autorizado e pelas exceções, ou por uma seleção criada no servidor com validade definida. Evite baixar todos os IDs para marcar uma caixa. Limite as exceções e transfira seleções extensas para o servidor. Calcule quantidade e valor sobre o conjunto correto e deixe claro quando um indicador abranger apenas a página.

Defina se a ação vale para o filtro no momento da execução ou para uma seleção fixa. Se a pessoa aprovou uma lista específica, use uma versão ou fotografia verificável. Dois conjuntos diferentes podem ter a mesma quantidade e soma. Ao mudar filtros, sessão ou permissões, descarte a seleção incompatível. Ao executar, revalide acesso e elegibilidade no servidor. Teste exclusões individuais, troca de página e alteração concorrente antes de confirmar.

## Exportação

**Exportar CSV** envia os filtros ativos e a seleção de colunas à operação dedicada `POST /tarefas/exportacoes`. A exportação valida ambas as entradas e itera em lotes com ordenação estável, mantendo a projeção limitada às colunas pedidas e às chaves internas necessárias para percorrer os registros. Para arquivos grandes, retorne um identificador de trabalho e permita consultar o andamento e acessar o arquivo dentro do escopo autorizado. O CSV inclui todos os resultados filtrados, independentemente da página em que a ação começou.

Na exportação dos 50 mil resultados de contatos deste exemplo, crie um trabalho em fila com o termo e os filtros. O worker lê lotes limitados na fonte e grava o CSV por partes ou em fluxo, com concorrência limitada. Registre o progresso após a gravação durável de cada parte e proteja a saída contra linhas duplicadas em retentativas. Autorize a criação, o acesso ao progresso e o download. A tabela continua carregando uma página por vez enquanto o arquivo é gerado.

## Evidências no navegador

Antes de entregar, abra a aba **Rede** e capture os fluxos afetados. Comece pela abertura da tela e repita as ações relevantes, como trocar filtros, digitar, abrir um modal ou exportar. Use dados representativos e diferencie as medições com cache frio das medições com cache reaproveitado.

Registre a ação, o ambiente, o perfil de rede, o volume e a amostra. Por fluxo, anote o número de chamadas, os bytes transferidos e o tempo até o conteúdo utilizável. Nos GETs relevantes, confira na resposta quais campos e quantos registros vieram, além de status, ordem de disparo, tamanho e duração. Registre números e campos com dados fictícios ou agregados ao compartilhar a evidência.

| Cenário | Evidência esperada |
|---|---|
| Abrir e navegar na tabela com 1.200 tarefas | Até 20 linhas por resposta no exemplo. Registros sem lacunas ou duplicatas em páginas consecutivas de uma base estável. Nenhum detalhe ou aba secundária na carga inicial. |
| Buscar `ABC` entre 50 mil resultados e pedir um limite excessivo | A fonte aplica o recorte e a API respeita o máximo. Os resultados seguem uma ordem estável e cada linha contém apenas ID, nome, e-mail e telefone. O detalhe só aparece na Rede depois de clicar em Editar. |
| Navegar por duas páginas com itens relacionados | Cada lote de relações usa só os IDs da página autorizada. As contagens coincidem com a fonte, inclusive quando há mais registros do que o limite de uma resposta de detalhe. Vínculos sem acesso ficam fora. |
| Atrasar ou provocar falha no resumo | Lista utilizável antes do resumo. Skeleton, erro com nova tentativa e zero verdadeiro aparecem em seus estados correspondentes. |
| Abrir, avançar, voltar e trocar de empresa | Uma leitura por página nova. Retorno imediato aproveita a página se ainda válida. A troca descarta dados e seleções incompatíveis. A ausência de empresa elegível impede a leitura. |
| Buscar com Enter antes da consulta automática e limpar durante a resposta | Uma busca para o mesmo critério. O cancelamento impede as leituras dependentes, mesmo se a primeira resposta chegar. |
| Salvar com o mesmo registro aberto em dois blocos | Uma gravação, confirmação única por dado necessário e nenhuma leitura de seções inativas. Uma resposta anterior à gravação não desfaz a mudança. |
| Digitar abaixo do mínimo e inverter a ordem das respostas | Termo curto não gera consulta. O termo atual vence e o rótulo selecionado permanece disponível. |
| Limpar a busca e pressionar Enter | Zero chamadas de busca e nenhuma sugestão reaparece por resposta atrasada. A API rejeita ou responde vazio a uma chamada direta sem critério e sem consultar a tabela. |
| Buscar um termo comum em um acervo com milhões de documentos | A prévia de recentes retorna até 10 correspondências autorizadas. A data e o ID estabilizam a ordenação, e o plano comprova o custo da leitura. |
| Abrir o histórico em duas contas | Cada conta vê até 10 entradas próprias, inclusive a situação de histórico vazio. Nenhuma chamada ao endpoint de busca com critério vazio. |
| Abrir, fechar e trocar de item durante o carregamento | Modal imediato. Consulta por ID iniciada na abertura. Campos preenchidos com os dados do item atual. Histórico consultado ao abrir a aba. |
| Exportar da segunda página com filtros e colunas definidas | Exportação cobre a quantidade esperada em todo o conjunto filtrado. Cabeçalhos e permissões correspondem à seleção e à sessão. A tabela continua utilizável. |
| Interromper a exportação em fila após gravar um lote | O trabalho retoma com memória e concorrência limitadas. O arquivo final tem todas as linhas filtradas e autorizadas, sem duplicar o lote já gravado. |
| Abrir dois blocos com a mesma consulta e simular um 503 | Os blocos compartilham a chamada em andamento quando têm a mesma chave e o mesmo escopo. As novas tentativas são limitadas e espaçadas. Ao esconder a aba ou sair da tela, as consultas periódicas desse fluxo são suspensas. |

Quando houver lentidão, compare tempos de espera no navegador e no serviço. Inspecione o plano da consulta com dados representativos em ambiente de teste para verificar se os índices existentes atendem aos filtros e à ordenação usados. Investigue chamadas sequenciais que aumentem o tempo percebido mesmo quando cada chamada está dentro da meta.
