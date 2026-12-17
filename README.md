# Skills personalizadas

- [luna-slave](skills/luna-slave/SKILL.md) delega tarefas específicas a subagentes GPT Luna e mantém as decisões técnicas com o agente principal.
- [likeimfive](skills/likeimfive/SKILL.md) explica mudanças no código, bugs e decisões técnicas em linguagem simples, sem exigir conhecimento do projeto.
- [no-action](skills/no-action/SKILL.md) orienta a IA a trabalhar em modo de leitura e a pedir autorização antes de alterar o ambiente quando a mudança estiver fora do escopo solicitado.
- [noslop](skills/noslop/SKILL.md) ajuda a questionar premissas, seguir os padrões do projeto e fazer a menor mudança que resolve o problema.
- [parallel-safe](skills/parallel-safe/SKILL.md) orienta o trabalho simultâneo no mesmo repositório e ajuda a preservar as alterações de outras pessoas e agentes.
- [retro-environments](skills/retro-environments/SKILL.md) orienta a criação de cenários 3D retrô para jogos, da construção de mapas e modelos à iluminação e à renderização.
- [trim-pr](skills/trim-pr/SKILL.md) enxuga PRs grandes demais ou fora do escopo, mantém só o que foi pedido e segue os padrões do projeto.

## Instalar ou atualizar

Requer Bash, `curl`, `tar` e `rsync`. No Windows, use WSL. Execute um dos comandos abaixo em qualquer diretório, sem clone ou login.

**Codex**

```bash
(installer=$(curl -qfsSL https://raw.githubusercontent.com/leandro-nearo/nearo-skills/main/install.sh) && bash -s -- codex <<< "$installer")
```

**Claude Code**

```bash
(installer=$(curl -qfsSL https://raw.githubusercontent.com/leandro-nearo/nearo-skills/main/install.sh) && bash -s -- claude <<< "$installer")
```

**Codex e Claude Code**

```bash
(installer=$(curl -qfsSL https://raw.githubusercontent.com/leandro-nearo/nearo-skills/main/install.sh) && bash -s -- both <<< "$installer")
```

Os comandos instalam ou atualizam as skills do repositório e preservam arquivos locais adicionais. Os destinos padrão são `~/.codex/skills` e `~/.claude/skills`, com suporte a `CODEX_HOME` e `CLAUDE_CONFIG_DIR`.
