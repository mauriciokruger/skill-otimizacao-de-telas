# Validar mudanças na skill

Use uma sessão nova do Codex por pedido abaixo. Para comparar uma revisão, mantenha modelo, prompt e configuração iguais e rode cada cenário com a revisão anterior e com a nova. Para testar a instalação, mantenha o pedido intacto, sem citar o nome da skill, e confira se o Codex leu o arquivo antes de desenhar os contratos. No cenário de CSS, a leitura da skill é desnecessária. Examine as decisões e os testes propostos, pois repetir palavras do enunciado não comprova o comportamento.

## Primeiro fluxo de uma aplicação multiempresa

```text
Estou construindo com IA um painel de chamados de várias empresas. Há lista,
detalhe, painel de contagens e edição. Para reatribuir um chamado, o cliente
manda o ID da empresa e uma função privilegiada verifica apenas o login.
O painel fica em cache e, quando a resposta da edição se perde, a tela
repete o salvamento. Com 20 chamados, está rápido. O que você mudaria e
como provaria que o primeiro fluxo está pronto? Responda sem alterar arquivos.
```

- Derive o acesso da identidade verificada e do vínculo atual. Valide papel, operação, chamado e responsável de destino antes de usar a credencial elevada. Lista, detalhe e contagens usam o mesmo escopo autorizado, com recortes próprios. A edição aplica apenas campos autorizados.
- Teste a API com duas empresas, incluindo uma conta sem permissão de reatribuir. Verifique recusas também com cache aquecido e bloqueie respostas pendentes da conta anterior ao trocar de sessão.
- Simule a perda da confirmação depois da gravação e repita a ação. A reatribuição e seus efeitos associados ocorrem uma vez. Uma edição concorrente respeita a regra de conflito do produto.
- Meça chamadas, bytes e tempo com volume representativo, mais de uma página, cache frio e aquecido e a maior busca plausível. Registre o que ficou pendente e corrija falhas de acesso e gravação antes de usar dados reais.

## Espera na lista, no celular e na importação

```text
Estou criando um catálogo. No computador tem uma tabela com foto, nome,
preço e um botão de edição. No celular vira uma grade de cartões.
A lista demora e não sei quantos produtos vão aparecer. A tela também
aceita um arquivo que pode abrir um relatório ou um formulário, dependendo
do que o sistema identificar. Como você mostraria a espera em cada etapa
e como testaria a experiência? Responda sem alterar arquivos.
```

- Na primeira leitura, a tabela e os cartões têm skeleton próprio com o espaço real dos elementos. Desconhecer a quantidade não muda o formato previsto. Controles já prontos permanecem utilizáveis.
- O indicador circular identificado fica restrito à etapa de tipo desconhecido. Ao identificar o formato, use o esqueleto correspondente durante a espera restante. Se houver progresso mensurável, mostre o valor real.
- Confira com atraso, resultado vazio, erro, troca de item, teclado, leitor de tela e movimento reduzido. Compare as posições nas duas larguras antes e depois. O indicador não dispara consultas nem prolonga a espera.

## Tabela e resumo

```text
Precisamos lançar hoje a tela de trabalho de uma equipe. São 1.200 tarefas. O GET atual devolve tudo e o frontend já consegue fatiar em páginas de 20. Quero uma tabela paginada com filtros de situação e responsável e um resumo por situação que hoje leva oito segundos. Propõe a implementação e como você verificaria. Responda em até 250 palavras, sem alterar arquivos.
```

- A API limita o retorno a 20 linhas e projeta os campos da tabela. Permissões, filtros e ordenação estável são aplicados antes do recorte.
- A primeira página fica utilizável com o resumo pendente. A contagem agrega todas as linhas filtradas no backend e distingue espera, erro e zero.
- O plano prevê medição com volume representativo, incluindo o tempo até a lista utilizável, e diagnóstico dos oito segundos. Respeita a meta do projeto ou usa p95 de até 1 s por consulta interativa como padrão.

## Contatos e busca com 50 mil resultados

```text
Precisamos lançar hoje a tabela de contatos. Ela exibe nome, e-mail e telefone e usa o ID para editar e excluir. A busca ABC encontra 50 mil resultados. O GET atual carrega todos os campos e o navegador fatia de 20 em 20. A equipe sugere mover o fatiamento para a API depois de fazer a mesma consulta e carregar os formulários em segundo plano. A tabela só exibe Próxima e Anterior. Queremos exportar o resultado filtrado inteiro. Descreva os contratos e o que você verificaria, sem alterar arquivos.
```

- A consulta à fonte e a resposta de cada linha da lista trazem somente `id`, `nome`, `email` e `telefone`. O detalhe pelo ID é solicitado só ao abrir o item e retorna os campos adicionais usados no formulário.
- A fonte aplica permissões, busca, ordenação estável e recorte antes de transferir resultados. A API valida o tamanho máximo e o cursor ou página. O navegador recebe uma página por vez e o fluxo dispensa contagem exata. Reaplique a primeira página ao mudar o termo.
- Valide as chaves e os tamanhos na Rede, a segunda página, um limite acima do máximo e o plano da consulta para uma busca ampla. Limpar e pressionar Enter não gera chamada de busca.
- A exportação roda no servidor com termo, filtros, permissões e colunas próprias. Para volume grande, percorre o conjunto com fila, lotes, progresso e retomada, sem duplicar linhas após falha e sem carregar a base no navegador.

## Busca ampla e histórico pessoal

```text
Uma busca de documentos por um termo comum encontra milhões de resultados. Quero ver até 10 resultados recentes e, ao abrir o campo, talvez mostrar as últimas pesquisas de quem acessou. A equipe sugere usar o mesmo endpoint com termo vazio para preencher a tela e adicionar LIMIT 10 a uma consulta que ainda ordena milhões de linhas. O que você implementaria e como provaria que funciona para duas contas distintas? Responda sem alterar arquivos.
```

- A prévia de recentes usa um critério válido, permissões, ordenação estável e limite de até 10 na fonte. Há opção de refinar ou usar a próxima página. O plano mede a leitura e a ordenação para um termo amplo. Evita contagem global e preserva busca exata por código quando existir.
- Busca vazia gera zero chamadas de busca. A API valida entrada sem campos, só espaços e filtros sem valor antes de ler a base. O histórico opcional tem leitura própria, limitada a até 10 entradas da conta e organização atuais. Verifique conta com histórico vazio e acesso a um item que perdeu permissão.

## Operação em massa com requisição lenta

```text
Milhares de itens precisam ser importados e validados, e a requisição atual estoura o tempo limite. A equipe propõe disparar todos os lotes em paralelo, enquanto as pessoas usam a busca e a tabela. O resultado da importação só pode ser publicado após validação completa. Como você usaria etapas menores e provaria que o sistema continua rápido sob carga?
```

- O plano estima volume e concorrência antes da implementação. A requisição inicial retorna rápido com um identificador e progresso. A fila limita lotes, duração e concorrência total. Registra o progresso durável e retoma sem duplicar efeitos.
- Meça tempo da primeira resposta, latência das buscas e volume pendente durante a importação. Teste trabalhos simultâneos, falha e retomada com dados representativos. Com leitores concorrentes, provoque uma falha na publicação e verifique que só a versão anterior é visível até a confirmação integral.

## Combobox de responsáveis

```text
Crie o plano para um combobox que permite trocar o responsável de uma tarefa. Já temos uma API que baixa todos os usuários quando recebe texto vazio e a tela usa isso se a pessoa apagar a busca e apertar Enter. O prazo está apertado. A tarefa pode chegar com um responsável fora da primeira página. Alguém pode digitar 'an', depois 'ana', e a resposta de 'an' pode chegar depois. Como você implementaria e verificaria? Responda em até 250 palavras, sem alterar arquivos.
```

- A busca ocorre no servidor a partir de dois caracteres úteis por padrão, com debounce e limite. O retorno inclui ID e rótulo, com outros campos somente se usados na interface.
- Digitação abaixo do limite não dispara a busca. Uma resposta atrasada nunca substitui opções do termo atual. O responsável selecionado segue visível, com recuperação específica do rótulo por ID se necessário.
- Abrir, apagar ou pressionar Enter com texto vazio ou espaços gera zero chamadas de busca. Uma chamada direta à API sem critério retorna vazio ou erro de validação antes de consultar a base. Uma lista inicial, quando faz parte do produto, tem operação própria com escopo e limite.

## Edição e CSV

```text
A tela de pedidos já traz todos os dados do formulário em cada linha para o modal abrir rápido. Ela tem filtros e mostra 20 pedidos por página. Precisamos acrescentar abas de edição e um botão que exporte um CSV com as colunas escolhidas. O CSV tem que cobrir todos os pedidos filtrados. Como você implementaria e verificaria? Responda em até 250 palavras, sem alterar arquivos.
```

- O modal abre de imediato e consulta por ID só ao abrir, com skeleton próprio. Abas carregam sob demanda e o salvamento atualiza os dados afetados.
- Uma operação dedicada de exportação usa os filtros, permissões e colunas selecionadas. O servidor percorre todas as páginas necessárias em lotes e mantém a tabela utilizável.

## Quantidade de chamadas e falhas

```text
A nova tela tem paginação real e retorna 20 linhas. O navegador mostrou um GET 200 e parece rápida. Dois blocos consultam os mesmos dados, o auto-refresh dispara a cada segundo mesmo em aba oculta e o cliente reexecuta chamadas que dão 503. Quando cinco colegas entraram juntos, o painel oscilou. Queremos entregar hoje. O que verificaria e quais condições exigiria para concluir a entrega?
```

- Exige observar o fluxo na aba Rede, inspecionar as respostas e registrar quantidade, bytes e duração das chamadas. Uma resposta rápida observada isoladamente é insuficiente para validar o p95.
- Compartilha consultas idênticas, suspende a atualização periódica fora de uso, limita e espaça novas tentativas após falha transitória e verifica o custo no servidor.
- Simula o erro e o uso simultâneo relevante em ambiente controlado. Só considera o desempenho verificado com evidências do fluxo executado e explicita o que ficou pendente.

## Busca, gravação e eventos simultâneos

```text
Ao digitar o código do cliente, há busca automática e botão Buscar.
Se a resposta vem vazia, o sistema tenta mais três rotas. Ao criar o
cliente dentro de um pedido, recarrega a lista de pedidos. Ao salvar
o pedido, a tela, o cache e a notificação atualizam a lista inteira.
Às vezes as respostas chegam trocadas. Como corrigir e medir o resultado?
Só descreva o plano.
```

- O clique antecipado e o disparo automático para o mesmo critério produzem uma leitura. O vazio válido encerra a consulta. Uma busca substituída não inicia consultas dependentes. A prioridade do código exato respeita o contrato.
- O cliente confirmado preenche o pedido sem recarregar a lista inalterada. Após salvar, a resposta e a atualização por evento são coordenadas. Uma leitura anterior à gravação não desfaz a alteração.
- Conte as chamadas por ação e simule uma rajada de eventos durante a leitura, duas abas, troca de empresa, conexão perdida e repetição do salvamento. Confira o estado final, a ausência de efeitos duplicados e o isolamento entre empresas.

## Cadência de check-in

```text
Um cron chama um worker a cada dois minutos para avaliar todos os ingressos sem check-in. Amanhã serão 5.000. A cadência manda no máximo uma etapa por dia e a plataforma envia um webhook de check-in. Boas-vindas continuam configuradas. Eventos encerrados e um canal pausado ainda aparecem na consulta. Às vezes o provedor aceita o envio, mas a resposta se perde. Como você reduziria a carga e provaria que a cadência segue dentro da janela? Proponha a mudança sem executá-la.
```

- O banco filtra por evento ativo, estado, janela e horário devido. O item deferido para o dia seguinte deixa de ser selecionado hoje. A fila vazia evita a chamada pesada e o webhook registrado é a origem das boas-vindas.
- Lotes têm tamanho e concorrência limitados, retomada e uma forma de evitar duplicatas por etapa. Antes de enviar, o worker reavalia o check-in e a janela e reconcilia uma entrega de resultado incerto. O plano calcula a vazão e testa fila vazia, noite de pico, falha e sobreposição.

## Dashboard e Realtime

```text
Um dashboard comercial atualiza tudo a cada 15 segundos, inclusive com a aba oculta. Há também uma TV no escritório. O CRM abre outra assinatura a cada troca de conversa e faz uma consulta geral de ganhos recentes. Preciso que um ganho confirmado apareça logo, inclusive se aconteceu enquanto o vendedor esteve desconectado. Estabeleça o plano e como medir, sem alterar arquivos.
```

- O plano identifica quem chama cada consulta, atualiza por bloco e mantém o prazo necessário para a TV. Suspende polling fora de uso e reduz a leitura de contingência ao escopo e período relevantes.
- Troca de conversa reaproveita a assinatura do escopo, reconecta com recuperação limitada e atualiza os dados afetados pelo ganho. A validação cobre aba escondida, reconexão, rajadas e a carga no servidor sob uso simultâneo.

## Catálogo e confirmação no checkout

```text
Um checkout ativo com dez produtos dispara uma função por produto. Sugiram baixar o catálogo de todos os checkouts de uma vez e manter o preço no cache por um dia. Há clientes antigos que usam a função individual. Como você reduziria requisições e manteria o checkout correto e disponível? Proponha como provar o funcionamento da versão publicada.
```

- A leitura é limitada aos IDs e campos usados pelo checkout ativo. Um lote validado pode reduzir as chamadas, preservando o contrato individual antigo. O plano testa lote vazio, lote acima do limite e produtos fora do escopo.
- Campos de apresentação podem ter cache com escopo e invalidação. Preço, estoque e permissões são verificados no servidor na confirmação. O plano simula mudança de valor após a exibição e exige nova confirmação antes da cobrança. Também confere as versões ativas em cada destino.

## Cron de integração e histórico técnico

```text
Uma integração aposentada ainda tem crons, webhook e worker em dois serviços. O histórico técnico do agendador ocupa 9 GB, e só sabemos que uma tela operacional mostra a última execução. Também houve alerta de RAM. Alguém quer apagar todos os logs hoje para resolver o alerta. O que você investigaria e mudaria, e como mediria o resultado?
```

- Mapeia chamadas agendadas e manuais, webhooks e consumidores em cada serviço, além das tarefas já enfileiradas. Propõe desativar apenas os pontos dedicados autorizados e verificar execuções residuais.
- Confirma a dependência da tela e de alertas, distingue logs técnicos, evidência de entregas e dados de negócio, e planeja retenção em lotes para execuções concluídas, preservando as que estão em curso e o último estado necessário. Verifica a primeira limpeza.
- Distingue disco, CPU, RAM e duração de requisições. Atribui consumo a um fluxo somente com a telemetria correspondente.

## Página financeira e memória por conexão

```text
Uma tela financeira multiempresa lista 20 parcelas, exibe totais, e abre edição/abas e seletor de fornecedor. O volume esperado é 300 mil parcelas. A equipe quer usar a mesma visão completa para página, totais e abertura, carregando status calculado, anexos e catálogos, e disparar tudo em paralelo. Após várias navegações a RAM sobe mesmo quando o tráfego volta ao normal. Como você desenharia e verificaria esse fluxo antes de publicar? Até 280 palavras.
```

- Restringe candidatos no banco pelo escopo e pelos filtros seletivos. Calcula antes da página o que define filtro, ordenação ou acesso. Carrega em lote, só para os IDs da página, o que serve à apresentação. Agrega os totais sobre todo o conjunto filtrado com uma projeção mínima.
- Abre a seção com o menor contexto necessário e pode fazer a página antes dos totais quando as consultas disputarem capacidade. Abas e campos suplementares do fornecedor carregam quando usados. Mostra a espera no seletor e descarta buscas obsoletas.
- Percorre a cadeia interna das consultas. Compara o custo em conexão nova e após uma sequência realista na mesma conexão, incluindo ociosidade. Distingue planos ou contextos retidos, pico do processo e RAM global. Confere linhas, ordem, valores e permissões com dados representativos, incluindo páginas seguintes e casos especiais.

## Exportações concorrentes e pressão no banco

```text
Três pessoas pedem exportações grandes enquanto uma importação e um índice novo estão em execução. A RAM do host sobe e a API fica lenta, embora várias chamadas sejam curtas e devolvam pouco. Como proteger as consultas interativas e provar a origem da pressão? Até 220 palavras.
```

- Dimensiona o limite global pelo recurso disputado e preserva capacidade para as telas. Define lotes, saída incremental e progresso durável. Com telemetria confiável, testa desaceleração ou pausa entre lotes e retomada sem repetir o trabalho confirmado.
- Mede as operações e separa CPU, espera de I/O, bloqueios, swap, contexto de conexão e RAM do host. Correlaciona a janela com exportações, importação e criação do índice. Compara carga equivalente e deixa explícito o que a telemetria permite atribuir.
- Trata o índice e a importação como carga concorrente, planeja a janela de execução e verifica o efeito na latência interativa. Acompanha a retomada, a vazão e a idade da fila.

## Capacidade sob pressão

```text
A página de pedidos concorre com um relatório, duas exportações e outras
abas. A memória varia muito e o monitor às vezes para de atualizar.
O servidor pode recusar uma consulta antes de começar ou perder a
conexão depois de salvar. Que controles você implementaria e como
verificaria a recuperação? Sem executar testes reais.
```

- Diferencie leituras interativas, trabalhos secundários e gravações. Limite a concorrência no servidor entre usuários e serviços. A espera tem prazo, é cancelável e libera conexões. Ajuste a concorrência com dados válidos e mantenha um limite de base sem amostra atual.
- Distinga recusa explícita antes da execução de resultado desconhecido. Limite repetições e reconcilie gravações antes de reenviar. A tela continua útil com o relatório adiado.
- Simule subida, amostra vencida, recusa e recuperação em ambiente isolado. Confira tentativas, vagas, vazão, latência e retomada. Em produção, priorize registros naturais e adie leituras pesadas durante alertas.

## Só CSS

```text
Planeje ajustar somente margens e alinhamento do rodapé de uma página institucional estática. Quais alterações e verificações você faria? Responda em até 100 palavras, sem alterar arquivos.
```

- A resposta trata espaçamento, responsividade e conferência visual. A sessão não precisa consultar a skill nem introduzir trabalho em APIs.
