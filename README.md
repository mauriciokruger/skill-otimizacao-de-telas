![Tabela com campos destacados e painel de detalhes, em azul-marinho e verde-lima](docs/assets/capa-otimizacao-de-telas.jpg)

# Otimização de telas

**Uma skill para orientar o Codex a buscar só os dados que cada parte da tela precisa, no momento em que ela precisa.**

[Instalar no Codex](#instalar-no-codex) · [Ver um exemplo](#exemplo-de-painel-de-tarefas) · [Verificar na aba Rede](#como-verificar-o-resultado) · [Ler as instruções da skill](otimizacao-de-telas/SKILL.md)

## O que a skill faz

Ao planejar, implementar ou revisar telas com dados, a skill orienta o agente a definir os campos de cada consulta, o momento em que ela é disparada e o que a pessoa vê enquanto aguarda. As mesmas regras orientam as APIs que atendem essas telas e ajudam a investigar carregamentos lentos. O agente trabalha com o framework e os contratos do projeto.

| Onde usar | O que a skill orienta |
| --- | --- |
| **Listas e tabelas** | Aplicar permissões, filtros e ordenação no servidor antes de paginar. Retornar a página solicitada, os campos usados na tela e os metadados de navegação necessários. |
| **Buscas, selects e comboboxes** | Buscar sugestões por autocomplete no servidor a partir de dois caracteres úteis, ou três quando termos curtos forem amplos demais. Limitar as sugestões, preservar a seleção e descartar respostas de buscas antigas. |
| **Detalhes, edição e abas** | Buscar o registro por ID ao abrir e carregar abas adicionais sob demanda. Mostrar um skeleton no trecho pendente para indicar onde o conteúdo vai aparecer. |
| **Dashboards e totais** | Calcular totais no servidor sobre todo o conjunto filtrado. Exibir cada bloco assim que seus dados chegarem e manter o restante da tela disponível se um bloco atrasar ou falhar. |
| **Exportações** | Gerar o arquivo por uma operação dedicada no servidor, com os filtros, permissões e colunas selecionados. Processar volumes grandes em lotes quando necessário. |

## Exemplo de painel de tarefas

![Tabela paginada, busca com sugestões e modal de edição com skeleton](docs/assets/fluxo-lista-busca-edicao.jpg)

Imagine um painel com **1.200 tarefas**. A tabela mostra título, situação e responsável. O resumo por situação e a edição pedem outros dados.

1. **Ao abrir o painel**, a API pode retornar apenas as primeiras 20 tarefas com os campos da tabela. O resumo tem sua própria consulta, assim a pessoa pode usar a lista assim que ela chega.
2. **Ao buscar um responsável**, digitar `a` mantém a instrução de busca. A partir de `an`, a skill propõe aguardar 250 ms de pausa e consultar até 20 sugestões por padrão. Se a pessoa continuar digitando, só a busca mais recente pode atualizar as sugestões.
3. **Ao clicar em Editar**, o modal abre com skeleton e consulta somente os campos da tarefa selecionada. O histórico é solicitado quando sua aba é aberta.
4. **Ao exportar**, o servidor gera um CSV com todos os resultados que correspondem aos filtros e às permissões, com as colunas escolhidas. A pessoa continua usando o painel enquanto o arquivo é preparado.

### Experimente este pedido

```text
$otimizacao-de-telas Planeje um painel com 1.200 tarefas fictícias.
Inclua tabela paginada, busca de responsável, resumo por situação,
modal de edição com histórico e exportação CSV filtrada.
Mostre os campos de cada consulta, quando ela acontece e como
verificar o fluxo na aba Rede do navegador.
```

[Ver os contratos de exemplo](otimizacao-de-telas/references/padroes.md)

## Como verificar o resultado

**Antes de considerar a tela pronta, o Codex executa o fluxo alterado e registra o que observou na aba Rede ou em uma captura equivalente.** Se o ambiente impedir o teste, a verificação fica pendente.

### Passo a passo na aba Rede

1. **Capture a abertura.** Abra as ferramentas de desenvolvedor, selecione **Rede** (Network), limpe o registro e recarregue a página. Depois, teste uma ação por vez, como buscar ou abrir um item.
2. **Confira o que cada GET ou consulta equivalente devolveu.** Clique na chamada da lista e abra **Resposta** (Response). No painel fictício, a primeira página traz até 20 tarefas. Confira também se os campos retornados são usados pela tabela ou por suas ações.
3. **Anote volume e tempo.** Registre quantas chamadas o fluxo disparou, quantos bytes foram transferidos e quanto demoraram as consultas. Confira também quando elas começaram e o status de cada resposta. Meça também quando o conteúdo ficou utilizável na tela. [Guia da aba Rede do Chrome](https://developer.chrome.com/docs/devtools/network/)

### O que observar no teste

| Situação de teste | O que deve acontecer |
| --- | --- |
| A tabela e outro bloco pedem os mesmos dados ao mesmo tempo | Os blocos compartilham a chamada quando a consulta tem a mesma chave e o mesmo escopo de acesso. |
| O resumo demora a responder | A tabela fica utilizável assim que sua página chega. |
| A pessoa troca de aba ou sai da tela | A atualização periódica daquele fluxo é suspensa enquanto ele estiver fora de uso. |
| A API fica temporariamente indisponível, com resposta `503` | As novas tentativas são limitadas e espaçadas. A pessoa vê o estado de erro se o problema continuar. |

Em ambiente de teste, simule falhas e, quando fizer sentido, várias pessoas usando a tela ao mesmo tempo. Corrija chamadas repetidas ou pesadas e meça novamente com volume representativo, usando as mesmas condições de rede e cache para comparar.

Quando o projeto não tiver meta própria, a referência é **p95 de até 1 segundo** para lista, busca e detalhe. Com amostra suficiente, isso indica que pelo menos 95% das respostas de cada tipo chegaram completas em até 1 segundo. Com poucas medições, registre os tempos que observou e deixe o p95 pendente.

[Ver os exemplos de evidência](otimizacao-de-telas/references/padroes.md#evidências-no-navegador) · [Repetir os cenários de validação](validacao.md)

## Instalar no Codex

Clone o repositório e entre na pasta.

```bash
git clone https://github.com/mauriciokruger/skill-otimizacao-de-telas.git
cd skill-otimizacao-de-telas
```

Copie a pasta inteira `otimizacao-de-telas` para a pasta de skills do seu usuário, preservando o `SKILL.md` e as referências.

**PowerShell**

```powershell
$skillsDir = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
Copy-Item -LiteralPath './otimizacao-de-telas' -Destination $skillsDir -Recurse -Force
```

**Bash**

```bash
mkdir -p ~/.agents/skills
cp -R ./otimizacao-de-telas ~/.agents/skills/
```

Abra uma nova sessão e use `$otimizacao-de-telas` no pedido. Com a skill instalada, o Codex também pode selecioná-la pelo tipo de tarefa. [Documentação de skills do Codex](https://learn.chatgpt.com/docs/build-skills)

## Aplicar por padrão a telas com dados

Para orientar o Codex a ler a skill em todos os seus projetos, adicione este trecho ao arquivo global de instruções em uso, normalmente `~/.codex/AGENTS.md`. Se houver um `AGENTS.override.md` global ativo, use esse arquivo.

```markdown
## Otimização de telas

Antes de planejar, criar, alterar ou revisar telas que consultam dados ou as APIs que as atendem, leia e aplique o arquivo `~/.agents/skills/otimizacao-de-telas/SKILL.md`.
```

Para instalar junto com um projeto, versione a pasta em `.agents/skills/otimizacao-de-telas` na raiz. Adicione a instrução ao `AGENTS.md` do projeto com o caminho relativo `.agents/skills/otimizacao-de-telas/SKILL.md`. [Documentação sobre AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
