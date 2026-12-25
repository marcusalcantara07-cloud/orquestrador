# Orquestrador

Skill que planeja um projeto por sessão e prepara prompts de uma fase por vez para um agente executor, sem alterar arquivos.

## Instalação

Copie a pasta `.agents/skills/orquestrador` para o diretório de skills do agente:

- No projeto: `.agents/skills/orquestrador/`
- Para todos os projetos: `~/.agents/skills/orquestrador/`

A pasta deve conter o arquivo `SKILL.md`.

## Uso

- **OpenCode:** abra uma conversa no modo **Plan** e chame `@orquestrador`.
- **Codex:** chame `$orquestrador`.

## Memória do projeto

Antes de planejar, a skill verifica na raiz `PRD.md`, `decisoes.md`, `mistakes.md`, `design.md`, `changelog.md` e `AGENTS.md`. Ela também aceita documentação equivalente já existente no projeto, sem exigir arquivos duplicados.

## Limites

A skill não executa tarefas, não altera arquivos, não faz build e não faz commits. Ela analisa o projeto e prepara instruções para o executor.

## Licença

Licenciado sob MIT. Consulte o arquivo [LICENSE](LICENSE).
