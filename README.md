# Orquestrador

Skill para entender o estado de um projeto, planejar a próxima fase e preparar um prompt claro para o agente executor.

## O que faz

- Trabalha com um projeto por conversa e consulta as instruções e a documentação que já existem nele.
- Resume o estado, lacunas e riscos com base em arquivos e evidências.
- Define uma fase por vez, com resultado desejado e critérios de aceite verificáveis.
- Orienta validação ponta a ponta dos fluxos usados por pessoas.
- Ajusta as recomendações para projetos Android/Gradle, sites e apps desktop.

O orquestrador é uma skill de planejamento: ele não altera arquivos, executa código ou faz commits.

## Como usar

Abra o projeto e inicie a conversa em **Plan** no OpenCode. Chame a skill com `@orquestrador`.

No Codex, chame `$orquestrador`.

Exemplo de pedido:

> Analise o estado deste projeto e prepare o prompt da próxima fase para o executor. Inclua critérios de aceite e um checklist manual. Não faça alterações.

## Instalação

### Usar neste projeto

Abra o repositório no Codex ou no OpenCode. A skill já fica em:

```text
.agents/skills/orquestrador/SKILL.md
```

### Instalar para todos os projetos

Copie esse arquivo para `~/.agents/skills/orquestrador/SKILL.md`. O Codex e o OpenCode podem descobrir skills nesse diretório global.

No Windows PowerShell, depois de clonar este repositório:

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

Depois de instalar, inicie uma nova conversa e use `@orquestrador` no Plan do OpenCode ou `$orquestrador` no Codex.
