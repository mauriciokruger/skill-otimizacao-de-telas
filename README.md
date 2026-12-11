![Tabela com campos destacados e painel de detalhes, em azul-marinho e verde-lima](docs/assets/capa-otimizacao-de-telas.jpg)

# Otimização de telas e APIs

**Use esta skill ao desenvolver uma plataforma web com auxílio de IA, sempre que houver telas que consultam dados.** Ela orienta o Codex a definir permissões e contratos de dados, controlar a carga do servidor e verificar segurança e desempenho nos fluxos alterados.

[Quando usar](#quando-usar) · [Padrões técnicos](#padrões-técnicos) · [Exemplo](#exemplo-de-painel-de-tarefas) · [Validação na aba Rede](#como-verificar-o-resultado) · [Instalação](#instalar-no-codex)

## Quando usar

Aplique a skill em SaaS, CRMs, ERPs, e-commerce, portais e sistemas internos, do planejamento à revisão das telas e de suas APIs. Use também para diagnosticar telas lentas, como tabelas que baixam o cadastro inteiro, buscas que disparam a cada tecla ou painéis que aguardam um resumo para aparecer.

Os princípios se aplicam ao framework e à infraestrutura que o projeto já usa. O Codex trabalha com os contratos existentes e verifica quais consumidores precisam ser preservados.

### Comece por um fluxo completo

Se estiver começando do zero, escolha uma tela e implemente a lista, o detalhe e a principal ação antes de replicar o padrão. Defina quem pode acessar cada operação. Use dados fictícios com volume representativo e teste contas de escopos diferentes quando houver separação por empresa, papel ou proprietário. [Guia do primeiro fluxo seguro](otimizacao-de-telas/references/inicio-seguro.md)

```text
$otimizacao-de-telas Construa o primeiro fluxo de pedidos com lista, detalhe e edição.
Defina quem pode ler e editar cada pedido e quais campos cada ação usa.
Valide a paginação na fonte e teste a edição, incluindo acesso proibido
e o que acontece se a conexão cair enquanto o pedido é salvo.
Use dados fictícios representativos. Registre chamadas, bytes, tempo até
a tela ficar utilizável e quais verificações ficaram pendentes.
```

## Padrões técnicos

| Aspecto | O que a skill orienta |
| --- | --- |
| **Contratos de API** | Se a lista mostra nome, e-mail e telefone, a consulta seleciona somente esses campos e o ID usado nas ações. Campos adicionais são carregados ao abrir o detalhe ou a edição. |
| **Tabelas e paginação** | Toda listagem remota é paginada no backend, com permissões, filtros e ordenação aplicados na fonte. O navegador recebe só a página solicitada. |
| **Busca e autocomplete** | Buscas válidas entregam uma página por vez. Se a data for relevante, a primeira pode mostrar até 10 correspondências recentes. Busca vazia não dispara consulta. Autocomplete usa debounce e limite. O histórico opcional tem limite e escopo do usuário. |
| **Carregamento progressivo** | Separe lista, totais e detalhes. Priorize a página e carregue os totais depois se ambas as consultas disputarem capacidade. Abra o modal com skeleton e carregue as abas sob demanda. |
| **CPU, RAM e I/O no banco** | Restrinja os candidatos antes dos cálculos caros e complete os dados de apresentação só para a página. Meça o trabalho das consultas internas e a memória que permanece nas conexões reutilizadas. |
| **Carga do servidor** | Compartilhe chamadas idênticas em andamento no mesmo escopo de acesso. Evite consultas por linha, suspenda atualizações periódicas fora de uso e limite retentativas e concorrência conforme a capacidade do serviço. |
| **Funções, Realtime e filas** | Consulte quando houver ação, evento ou trabalho elegível. Reaproveite assinaturas, agrupe consultas e use lotes limitados e retomáveis para tarefas que crescem com a base. |
| **Operações de alto volume** | Planeje a carga e o tempo de resposta antes de construir. Divida o trabalho em etapas e use filas com concorrência limitada, progresso e retomada quando o processamento puder exceder o prazo da requisição. |
| **Crons e retenção** | Valide vazão e prazo antes de mudar a frequência. Identifique quem usa o histórico, expire logs técnicos elegíveis em lotes e meça disco, RAM, CPU e I/O separadamente. |
| **Exportações** | Gere o arquivo no servidor com a busca, os filtros e as colunas autorizadas, cobrindo todas as páginas filtradas. Para arquivos grandes, use fila com lotes, progresso, retomada e limite global de concorrência. |

[Ver os padrões de execução e observabilidade](otimizacao-de-telas/references/execucao-e-observabilidade.md) · [Consultar o exemplo financeiro](otimizacao-de-telas/references/padroes.md#lista-financeira-com-totais-e-detalhe)

## Exemplo de painel de tarefas

![Tabela paginada, busca com sugestões e modal de edição com skeleton](docs/assets/fluxo-lista-busca-edicao.jpg)

Uma equipe tem **1.200 tarefas**. A tabela mostra título, situação e responsável. Cada ação carrega um conjunto diferente de dados.

| Ação na tela | Requisição ilustrativa | Resposta esperada |
| --- | --- | --- |
| Abrir a lista de tarefas abertas | `GET /tarefas?situacao=aberta&pagina=1&limite=20` | Até 20 tarefas com os campos da tabela e a indicação da próxima página. |
| Exibir o resumo por situação | `GET /tarefas/resumo?situacao=aberta` | Contagens sobre todo o conjunto autorizado que corresponde aos filtros. A lista pode aparecer enquanto o resumo carrega. |
| Buscar um responsável | `GET /pessoas/opcoes?q=ana&limite=20` | Até 20 opções com ID, rótulo e apenas o contexto exibido. |
| Apagar a busca e pressionar Enter | Nenhuma chamada de busca | As sugestões são limpas e o responsável selecionado permanece visível. |
| Abrir a edição | `GET /tarefas/59/edicao` | Campos do formulário da tarefa 59. O histórico é consultado ao abrir sua aba. |
| Exportar o resultado filtrado | `POST /tarefas/exportacoes` | Arquivo ou identificador do processamento. A exportação cobre todo o conjunto filtrado e autorizado. |

Uma linha da primeira página pode ter esta projeção.

```json
{
  "id": 59,
  "titulo": "Revisar orçamento",
  "situacao": "aberta",
  "responsavelId": 42,
  "responsavelNome": "Ana Ribeiro"
}
```

[Ver os contratos de exemplo, incluindo contatos e busca paginada](otimizacao-de-telas/references/padroes.md#contatos-e-busca-paginada)

## Como verificar o resultado

**A verificação faz parte da entrega.** Execute a abertura da tela e as ações alteradas com volume representativo. Use a aba **Rede** (Network) ou uma captura equivalente. Se o ambiente impedir o teste, registre a verificação como pendente.

1. **Capture o fluxo.** Limpe o registro da aba Rede, recarregue a tela e reproduza uma ação por vez, como paginar, digitar uma busca ou abrir um item.
2. **Inspecione as respostas.** Abra **Resposta** (Response) no GET ou leitura equivalente. Confira quais campos e quantos registros vieram. Verifique o status, a ordem de disparo e a duração das chamadas.
3. **Meça o custo do fluxo.** Registre o número de chamadas, os bytes transferidos e o tempo até o conteúdo utilizável. Compare antes e depois com volume, rede e cache equivalentes quando estiver otimizando uma tela existente. [Guia da aba Rede do Chrome](https://developer.chrome.com/docs/devtools/network/)

| Cenário de teste | Critério de aceite |
| --- | --- |
| A base tem mais de uma página | Cada resposta respeita o limite e a navegação preserva filtros e ordem. |
| A busca encontra 50 mil resultados | A consulta à fonte devolve a página e apenas os campos da lista. A API impõe seu próprio limite e o detalhe é consultado quando o usuário abre o item. |
| Um resumo atrasa ou falha | A tabela segue utilizável e a falha fica restrita ao bloco do resumo. |
| Dois blocos pedem a mesma consulta | Uma chamada em andamento é compartilhada quando a chave e o escopo de acesso coincidem. |
| A aba fica inativa ou a API devolve `503` | As atualizações periódicas são suspensas fora de uso. Falhas transitórias recebem tentativas limitadas e espaçadas. |

Respeite a meta de desempenho do projeto. Na ausência dela, use **p95 de até 1 segundo** por tipo de consulta interativa (lista, busca e detalhe), do início da chamada ao recebimento completo da resposta. Registre ambiente, volume, rede, cache e tamanho da amostra. Com poucas medições, informe os tempos observados e deixe o p95 pendente. Teste uso simultâneo e falhas em ambiente controlado quando forem relevantes.

[Ver o roteiro de coleta de evidências](otimizacao-de-telas/references/padroes.md#evidências-no-navegador) · [Consultar os cenários de validação](validacao.md)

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

Antes de planejar, criar, alterar ou revisar telas que consultam dados e suas APIs, funções, filas ou crons, leia e aplique o arquivo `~/.agents/skills/otimizacao-de-telas/SKILL.md`.
```

Para instalar junto com um projeto, versione a pasta em `.agents/skills/otimizacao-de-telas` na raiz. Adicione a instrução ao `AGENTS.md` do projeto com o caminho relativo `.agents/skills/otimizacao-de-telas/SKILL.md`. [Documentação sobre AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
