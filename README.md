# Otimização de telas

Uma skill para agentes de desenvolvimento projetarem telas que pedem só os dados necessários para a ação atual. Ela orienta paginação e filtros no backend, busca incremental, detalhe por ID, carregamento por bloco e exportação sob demanda.

## Instalar no Codex

Clone o repositório.

```bash
git clone https://github.com/mauriciokruger/skill-otimizacao-de-telas.git
cd skill-otimizacao-de-telas
```

A partir do clone, copie a pasta `otimizacao-de-telas` para a pasta de skills do seu usuário.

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

Abra uma nova sessão e experimente `$otimizacao-de-telas Planeje uma tabela de tarefas com busca e edição`. O Codex também pode selecionar a skill pelo tipo de tarefa. [Documentação do Codex](https://learn.chatgpt.com/docs/build-skills)

## Aplicar em todos os seus projetos

Acrescente a instrução abaixo ao `AGENTS.md` da sua pasta de configuração do Codex, normalmente `~/.codex/AGENTS.md`. Se houver um `AGENTS.override.md` global ativo, adicione ao arquivo de instruções em uso.

> Antes de planejar, criar, alterar ou revisar telas que consultam dados ou as APIs que as atendem, leia e aplique o arquivo `~/.agents/skills/otimizacao-de-telas/SKILL.md`.

Para adotar com uma equipe, versione a pasta `otimizacao-de-telas` em `.agents/skills/` no repositório do projeto e coloque a mesma instrução no `AGENTS.md` do projeto, usando o caminho `.agents/skills/otimizacao-de-telas/SKILL.md` relativo à raiz. [Instruções de projeto no Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## Exemplos e validação

Os [contratos de exemplo](otimizacao-de-telas/references/padroes.md) usam dados fictícios e trazem um roteiro para inspecionar as requisições no navegador. Os [cenários de validação](validacao.md) ajudam a testar mudanças na skill com pedidos reais de desenvolvimento.
