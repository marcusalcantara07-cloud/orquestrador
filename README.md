# Orquestrador

Skill que planeja um projeto por sessão e prepara prompts de uma fase por vez para um agente executor, sem alterar arquivos.

## Instalação

### Usar neste projeto

Ao abrir este repositório no Codex ou no OpenCode, a skill fica disponível em:

```text
.agents/skills/orquestrador/SKILL.md
```

### Instalar para todos os projetos

Copie o arquivo `SKILL.md` para `~/.agents/skills/orquestrador/`. Depois de clonar este repositório, os comandos são:

No Windows PowerShell:

```powershell
$destination = Join-Path $HOME '.agents\skills\orquestrador'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item '.\.agents\skills\orquestrador\SKILL.md' (Join-Path $destination 'SKILL.md')
```

No macOS ou Linux:

```sh
mkdir -p "$HOME/.agents/skills/orquestrador"
cp .agents/skills/orquestrador/SKILL.md "$HOME/.agents/skills/orquestrador/SKILL.md"
```

## Como usar

- **OpenCode:** abra uma conversa em modo **Plan** e chame `@orquestrador`.
- **Codex:** chame `$orquestrador`.

Exemplo de pedido:

> Analise o estado deste projeto e prepare o prompt da próxima fase para o executor. Inclua critérios de aceite e um checklist manual. Não faça alterações.

## Memória do projeto

Antes de planejar, a skill verifica na raiz `PRD.md`, `decisoes.md`, `mistakes.md`, `design.md`, `changelog.md` e `AGENTS.md`. Ela também aceita documentação equivalente já existente no projeto, sem exigir arquivos duplicados.

## Limites

A skill não executa tarefas, não altera arquivos, não faz build e não faz commits. Ela analisa o projeto e prepara instruções para o executor.

## Licença

Licenciado sob MIT. Consulte o arquivo [LICENSE](LICENSE).
