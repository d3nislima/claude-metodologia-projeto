# Metodologia de Projeto — Kit de Skills

Sistema de trabalho assistido por IA para manter projetos organizados, com contexto
persistente entre sessões, máquinas e agentes (local, mobile, remoto). Aplicável a
qualquer projeto sob controle de versão (software, infraestrutura, dados, pesquisa,
documentação).

## Conteúdo

| Skill | Função |
|---|---|
| `metodologia-projeto` | Bootstrap do sistema num projeto novo ou existente (roda uma vez). |
| `resume` | Início de sessão: sincroniza com o remoto e reconstrói o contexto. |
| `wrapup` | Término de sessão: registra decisões e atualiza a memória versionada. |

As três são interdependentes: `metodologia-projeto` monta a estrutura; `resume`/`wrapup`
operam o ciclo diário sobre ela.

## Instalação

Copie as três pastas para o diretório de skills do Claude Code do usuário:

```bash
cp -R skills/* ~/.claude/skills/
```

Após isso, ficam disponíveis como `/metodologia-projeto`, `/resume` e `/wrapup`.

## Uso

1. Abra o Claude Code num repositório (rode `git init` se ainda não for um).
2. Invoque `/metodologia-projeto` (ou peça "aplique a metodologia neste repositório").
   - Projeto vazio: a estrutura é criada do zero a partir de algumas perguntas.
   - Projeto existente: a estrutura é inferida dos artefatos, sem sobrescrever nada seu.
3. Revise o `CLAUDE.md` e o `.claude/memory/project_state.md` gerados e commite.
4. Da segunda sessão em diante: inicie com `/resume`, encerre com `/wrapup`.

## Princípio

Memória no repositório, não na ferramenta. Decisões com justificativa registrada. Mudanças
pequenas e rastreáveis. Qualquer agente retoma o projeto com o contexto completo via
sincronização do repositório.
