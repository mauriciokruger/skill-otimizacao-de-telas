# Carregamento que acompanha o conteúdo

Identifique a menor região que depende da operação. Use o mesmo componente de layout, a mesma configuração de colunas e os mesmos estilos de tamanho e espaçamento nos estados pendente e pronto. Leia o desenho atual da tela antes de criar o skeleton. Em uma tela nova, desenhe os dois estados juntos.

## O que aparece enquanto os dados chegam

| Região pendente | Como representar |
| --- | --- |
| Tabela ou lista | Mantenha título, filtros e cabeçalhos conhecidos. Repita algumas linhas que caibam na área visível. Use círculos para fotos, barras para textos, valores à direita e formas curtas para etiquetas e botões. Respeite as colunas visíveis para aquele usuário. |
| Lista que vira cartões no celular | Troque o esqueleto no mesmo ponto em que o conteúdo muda. Reserve a área da foto, as linhas de título e subtítulo e o espaço de cada ação. |
| Formulário, janela de edição ou aba | Abra a estrutura com título, rótulos e botão de fechar. Reserve a área de cada campo pendente. Preserve dados já disponíveis e edições locais. Carregue só a aba aberta. |
| Busca com sugestões | Antes do mínimo de caracteres, explique o que digitar. Com uma busca válida em andamento, desenhe as linhas das opções e anuncie “Buscando clientes…”. Ao limpar ou fechar, retire a espera e ignore a resposta anterior. |
| Painel, total ou gráfico | Mantenha o título e o tamanho de cada bloco. Reserve a posição do número ou a área do gráfico. Evite saldos, eixos e tendências fictícias. A tabela pode ficar pronta primeiro. |
| Próxima página ou rolagem contínua | Preserve a navegação e substitua apenas as linhas pendentes. Ao acrescentar uma página, coloque o skeleton no fim da lista, mantendo os itens anteriores e a posição da rolagem. |
| Resultado de formato desconhecido | Use um indicador circular com texto no local da ação, por exemplo “Identificando o tipo de arquivo…”. Se o sistema identificar uma planilha e ainda estiver lendo as linhas, troque para o skeleton da grade. |

Use as cores e os componentes do projeto. Varie as larguras conforme o conteúdo esperado e mantenha medidas estáveis. Evite retângulo único sobre a tela, blocos aleatórios e animação intensa. Limite os elementos à área útil, mesmo quando há milhares de registros. Gere as formas localmente, sem buscar imagens ou dados para desenhá-las.

## Durante a operação

1. **Primeira leitura.** Exiba o skeleton enquanto o bloco estiver pendente. Com resposta válida já disponível, renderize-a de imediato. Vincule a espera à mesma operação que alimenta a tela, incluindo a fila. Uma resposta antiga não pode encerrar o indicador da ação atual.
2. **Atualização.** Se os dados ainda corresponderem à consulta e ao acesso atuais, preserve conteúdo, rolagem e foco. Use “Atualizando…” no bloco. Iniba ações que dependam de confirmação atual. Ao mudar o escopo, retire os dados incompatíveis, inclusive seleções, antes de exibir o novo estado pendente.
3. **Gravação.** Mostre “Salvando…” ou “Excluindo…” no controle acionado, preserve sua largura e bloqueie o reenvio por clique e teclado. Mantenha o rascunho em caso de erro. Se a confirmação se perder, consulte o estado da operação antes de oferecer repetição. Em tarefas longas, diferencie fila, execução e conclusão. Mostre contagem ou percentual só com dados reais.
4. **Fim da espera.** Exiba conteúdo ou vazio apenas após sucesso. Em erro, explique o que falhou e como recuperar o bloco sem reiniciar os outros. Se o dado anterior continuar válido para exibição, indique que a atualização falhou. Trate cancelamento por troca de tela sem alerta indevido. Limite a espera e ofereça saída quando o prazo acabar.

## Acessibilidade e verificação

- Marque a região em atualização com `aria-busy="true"` e retire a marca ao terminar. Oculte as formas decorativas com `aria-hidden="true"` e mantenha-as fora da ordem de foco. Use uma mensagem curta em `role="status"` fora da região ocupada, sem mover o foco nem anunciar cada linha, tecla ou quadro da animação. [WAI-ARIA sobre aria-busy](https://www.w3.org/TR/wai-aria-1.2/#aria-busy) · [Mensagens de estado](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)
- Respeite `prefers-reduced-motion: reduce`. Mantenha as formas estáticas e a mensagem compreensível sem o giro ou a pulsação. Confira contraste, teclado e leitura por tecnologia assistiva.
- Atrase uma resposta por vez em teste. Compare capturas do carregamento e do resultado nas mesmas larguras de computador e celular. Confira se cabeçalhos, controles e colunas permanecem no lugar e se o foco continua no campo ativo.
- Simule cache válido, resposta vazia, falha parcial, troca rápida de item e demora na gravação. Verifique que a espera termina, a tentativa de recuperação afeta só o bloco falho e o clique duplo gera uma única gravação. Na aba Rede, confirme que mostrar o carregamento não inicia consultas adicionais. Meça até o primeiro conteúdo **utilizável**, além da aparição do skeleton.
