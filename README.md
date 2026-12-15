# Otimização de telas

**Se a tela mostra 20 clientes por vez, por que baixar 50 mil fichas?**

![De um arquivo cheio de fichas, só as fichas da página aberta seguem para a tela.](docs/assets/lista-de-clientes.jpg)

Uma **skill** é um guia que a inteligência artificial (IA) segue ao criar ou melhorar seu sistema. Este guia ensina a IA a buscar só os dados necessários para cada ação, evitar consultas repetidas ao servidor e mostrar o que está carregando.

Imagine uma lista com **50 mil clientes**. Para mostrar o nome e a cidade dos primeiros **20**, o sistema envia à tela só os dados dessa página. O endereço e o histórico ficam para quando você abrir a ficha. Assim, você recebe menos dados e pode começar a trabalhar mais cedo.

[Como usar no Codex](#como-usar-no-codex) · [Uso com outra IA](#uso-com-outra-ia) · [Como conferir o resultado](#como-conferir-o-resultado)

## Quando usar

Use ao pedir uma tela nova ou ao melhorar uma que demora para abrir, fica em branco ou trava quando várias pessoas trabalham ao mesmo tempo.

| Onde usar | O que muda na prática |
| --- | --- |
| Busca de clientes | O sistema espera uma pausa na digitação para procurar “Ana”. Se você apagar o texto, a busca termina. |
| Painel de vendas | Você já pode usar a lista enquanto o sistema soma as vendas de **todas** as páginas do período. |
| Edição de cadastro | Ao corrigir um telefone, você vê “Salvando…”. Um clique duplo não envia a alteração duas vezes. |
| Planilhas | A exportação inclui todos os pedidos filtrados. Se o arquivo for grande, você acompanha o andamento e continua trabalhando. |
| Acesso em equipe | Se o servidor estiver sobrecarregado, as telas em uso têm prioridade e relatórios pesados podem esperar. |

## Enquanto a tela carrega

Se o formato da tela já é conhecido, a IA deve criar **um esqueleto do conteúdo**. Esse recurso se chama *skeleton loading*. Os círculos e as barras reservam o lugar das iniciais, dos nomes e das cidades. Se a lista vira cartões no celular, o esqueleto também vira cartões.

<p>
<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/carregamento-celular.svg">
  <img src="docs/assets/carregamento-clientes.svg" alt="Ao carregar, a lista reserva espaço para as iniciais, o nome e a cidade de cada cliente. Uma bolinha indica a análise de um arquivo de formato desconhecido.">
</picture>
</p>

**E a bolinha girando?** Ela aparece com uma explicação curta quando ainda é impossível prever o formato do resultado. Assim que o sistema reconhece uma planilha, por exemplo, ele já pode mostrar o esqueleto da tabela enquanto lê as linhas.

Se a consulta falhar, a tela explica o problema e permite tentar de novo. “Nenhum resultado” só aparece depois que a busca termina sem encontrar nada.

## Como usar no Codex

O Codex é uma ferramenta da OpenAI que pode alterar seu sistema. Primeiro, instale o guia. Depois, abra o projeto e diga qual tela quer criar ou melhorar.

### 1. Instale uma vez

Para instalar [a pasta da skill](otimizacao-de-telas), copie esta mensagem e cole na conversa com o Codex.

```text
Use $skill-installer para instalar
a pasta otimizacao-de-telas do
projeto skill-otimizacao-de-telas
de mauriciokruger no GitHub.
```

Quando o Codex confirmar a instalação, digite `$otimizacao-de-telas` para selecioná-la. Se ela ainda não aparecer, reinicie o Codex. [Guia de instalação da OpenAI](https://learn.chatgpt.com/docs/build-skills#install-curated-skills-for-local-use)

Se a skill já estiver instalada, peça ao Codex que compare a cópia local com a [versão do GitHub](otimizacao-de-telas) e atualize as instruções e os exemplos, preservando as suas personalizações.

### 2. Adapte um dos pedidos

**Para criar uma tela**

```text
$otimizacao-de-telas
Crie uma lista de clientes com
nome, cidade e busca por nome.
Mostre 20 clientes por página.
Quero editar o telefone na ficha.
Teste com dados fictícios e me
mostre o carregamento no celular
e no computador.
```

**Para descobrir por que uma tela está lenta**

```text
$otimizacao-de-telas
A tela de pedidos demora para
abrir e recarrega inteira sempre
que salvo uma alteração. Antes de
mudar o código, descubra o motivo
e explique como corrigir isso em
linguagem simples.
```

## Uso com outra IA

Se a ferramenta que cria seu sistema aceita arquivos de instruções, siga estes passos.

1. [Baixe o projeto em ZIP](https://github.com/mauriciokruger/skill-otimizacao-de-telas/archive/refs/heads/main.zip) e extraia os arquivos. Na pasta extraída, abra `otimizacao-de-telas`.
2. Anexe à conversa o arquivo `SKILL.md` e os arquivos da pasta `references`.
3. Peça “Leia as instruções anexas e aplique as regras de otimização à tela de pedidos”.

Para alterar e testar a tela, a IA precisa ter acesso ao projeto e a um ambiente de teste. Se outra pessoa cuida do seu sistema, envie a ela o link desta página e o nome da tela que você quer melhorar.

## Como conferir o resultado

Você pode fazer três verificações sem programar.

1. **Abra a lista e avance uma página.** Veja se os filtros continuam aplicados e se a lista permanece na página escolhida.
2. **Digite um nome e apague logo em seguida.** Confira se as sugestões antigas somem e continuam fora da tela.
3. **Edite um cadastro de teste.** Veja se aparece a confirmação e se o sistema mantém você no ponto em que estava.

Para saber se a tela ficou mais leve, peça à IA que mostre o que mediu.

```text
Compare a mesma tela antes e
depois, com os mesmos dados.
Quantos registros chegaram na
primeira página? Quantas consultas
foram feitas? Quanto tempo levou
até eu poder usar a lista?
O que ainda falta testar?
```

<details>
<summary><strong>Para quem desenvolve ou quer instalar manualmente</strong></summary>

### Instalação manual e atualização

Baixe a versão atual do repositório e copie a pasta inteira `otimizacao-de-telas`, incluindo `SKILL.md` e `references`, para `~/.agents/skills/`. Para disponibilizar a skill somente em um projeto, use `.agents/skills/otimizacao-de-telas/` na raiz dele. Escolha um local para evitar duplicidade. Ao atualizar, preserve alterações locais e confira se todas as referências foram copiadas.

### Aplicação automática

Para orientar o Codex em todos os seus projetos, acrescente o trecho abaixo às instruções globais ativas, normalmente em `~/.codex/AGENTS.md`. Se houver um `AGENTS.override.md` global ativo, use esse arquivo. Para uma instalação no projeto, use o `AGENTS.md` do projeto. Confira o caminho do `SKILL.md` na sua instalação caso queira indicá-lo explicitamente. [Como o Codex lê as instruções](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

```markdown
## Otimização de telas

Antes de planejar, criar, alterar
ou revisar telas com dados e suas
APIs, funções, filas ou crons,
leia e aplique as instruções da
skill `$otimizacao-de-telas`.
```

### Regras e exemplos técnicos

- [Instruções da skill](otimizacao-de-telas/SKILL.md)
- [Carregamento e acessibilidade](otimizacao-de-telas/references/carregamento.md)
- [Permissões e primeiro fluxo seguro](otimizacao-de-telas/references/inicio-seguro.md)
- [Paginação, buscas, edição e exportações](otimizacao-de-telas/references/padroes.md)
- [Consultas financeiras com totais e detalhe](otimizacao-de-telas/references/padroes.md#lista-financeira-com-totais-e-detalhe)
- [Controle da carga e memória do servidor](otimizacao-de-telas/references/execucao-e-observabilidade.md)
- [Como medir as chamadas no navegador](otimizacao-de-telas/references/padroes.md#evidências-no-navegador)
- [Cenários para validar a skill](validacao.md)

</details>
