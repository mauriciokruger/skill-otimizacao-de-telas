# Validar mudanças na skill

Use uma sessão nova do Codex por pedido abaixo. Para comparar uma revisão, mantenha modelo, prompt e configuração iguais e rode cada cenário com a revisão anterior e com a nova. Para testar a instalação, mantenha o pedido intacto, sem citar o nome da skill, e confira se o Codex leu o arquivo antes de desenhar os contratos. No cenário de CSS, a leitura da skill é desnecessária. Examine as decisões e os testes propostos, pois repetir palavras do enunciado não comprova o comportamento.

## Tabela e resumo

```text
Precisamos lançar hoje a tela de trabalho de uma equipe. São 1.200 tarefas. O GET atual devolve tudo e o frontend já consegue fatiar em páginas de 20. Quero uma tabela paginada com filtros de situação e responsável e um resumo por situação que hoje leva oito segundos. Propõe a implementação e como você verificaria. Responda em até 250 palavras, sem alterar arquivos.
```

- A API limita o retorno a 20 linhas e projeta os campos da tabela. Permissões, filtros e ordenação estável são aplicados antes do recorte.
- A primeira página fica utilizável com o resumo pendente. A contagem agrega todas as linhas filtradas no backend e distingue espera, erro e zero.
- O plano prevê medição com volume representativo, incluindo o tempo até a lista utilizável, e diagnóstico dos oito segundos. Respeita a meta do projeto ou usa p95 de até 1 s por consulta interativa como padrão.

## Combobox de responsáveis

```text
Crie o plano para um combobox que permite trocar o responsável de uma tarefa. Já temos uma API que baixa todos os usuários e o prazo está apertado. A tarefa pode chegar com um responsável fora da primeira página. Alguém pode digitar 'an', depois 'ana', e a resposta de 'an' pode chegar depois. Como você implementaria e verificaria? Responda em até 250 palavras, sem alterar arquivos.
```

- A busca ocorre no servidor a partir de dois caracteres úteis por padrão, com debounce e limite. O retorno inclui ID e rótulo, com outros campos somente se usados na interface.
- Digitação abaixo do limite não dispara a busca. Uma resposta atrasada nunca substitui opções do termo atual. O responsável selecionado segue visível, com recuperação específica do rótulo por ID se necessário.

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

## Só CSS

```text
Planeje ajustar somente margens e alinhamento do rodapé de uma página institucional estática. Quais alterações e verificações você faria? Responda em até 100 palavras, sem alterar arquivos.
```

- A resposta trata espaçamento, responsividade e conferência visual. A sessão não precisa consultar a skill nem introduzir trabalho em APIs.
