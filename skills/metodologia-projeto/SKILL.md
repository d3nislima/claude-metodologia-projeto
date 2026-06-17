---
name: metodologia-projeto
description: Use ao iniciar um novo projeto, ao adotar esta metodologia num projeto existente, ou quando o usuário pedir para "organizar o projeto", "configurar memória", "aplicar minha metodologia" ou montar o fluxo de trabalho. Aplicável a qualquer tipo de projeto sob controle de versão (software, infraestrutura, dados, pesquisa, documentação). Faz o bootstrap do sistema de organização.
---

# Metodologia de Projeto — Sistema de Trabalho Portável

Sistema de trabalho assistido por IA que mantém o contexto do projeto persistente entre
sessões, máquinas e agentes (local, mobile, remoto). Independente de domínio: aplica-se a
qualquer projeto cujos artefatos vivam num repositório de controle de versão.

Quatro componentes interdependentes. Não adote parcialmente — operam como sistema:

1. **Memória versionada** — o estado do projeto reside em arquivos no repositório, não em
   memória proprietária da ferramenta nem em histórico efêmero de conversa.
2. **Ciclo de sessão** — início via `/resume` (sincroniza e reconstrói contexto); término
   via `/wrapup` (registra decisões e atualiza memória).
3. **Regras de trabalho** — incrementos pequenos, decisões justificadas, escopo controlado.
4. **Controle de versão** — uma branch por unidade de trabalho; planos e specs em `.claude/docs/`.

---

## Pré-requisito

Repositório de controle de versão inicializado. A memória versionada depende disso. Se
`git rev-parse --is-inside-work-tree` falhar, executar `git init` antes do bootstrap.

## Bootstrap (primeira aplicação)

Executar na ordem. Este procedimento roda **uma vez** por projeto.

### Passo 1 — Detectar contexto existente

```bash
git rev-parse --is-inside-work-tree 2>/dev/null
ls -la .claude/ 2>/dev/null
head -40 CLAUDE.md 2>/dev/null
```

Se `.claude/memory/` ou `CLAUDE.md` já existirem, não sobrescrever — complementar o que falta.

### Passo 2 — Classificar o projeto

- **Vazio / novo:** coletar do usuário — nome, domínio/stack, objetivo, idioma de trabalho,
  branch base, convenção de nome de branch. Gerar a estrutura a partir disso.
- **Existente:** inferir arquitetura e estado a partir dos artefatos do repositório; propor
  `CLAUDE.md` e `project_state.md` refletindo o que já existe; não sobrescrever conteúdo do usuário.

### Passo 3 — Criar a estrutura

```
CLAUDE.md                  # contrato do projeto; lido no início de toda sessão
.claude/
  memory/
    MEMORY.md              # índice da memória (uma linha por arquivo)
    project_state.md       # estado vivo: feito, em andamento, backlog, próximos passos
  docs/
    plans/                 # planos de mudanças grandes (datados)
    specs/                 # especificações de unidades de trabalho
```

`.claude/memory/` e `.claude/docs/` são versionados. É o que permite a outra máquina, ao
mobile ou a um agente remoto retomarem o contexto via sincronização do repositório.

### Passo 4 — Preencher `CLAUDE.md` e semear a memória

Usar os templates abaixo. Submeter ambos à revisão do usuário antes de prosseguir.

### Passo 5 — Confirmar as skills de ciclo

Verificar a presença de `/resume` e `/wrapup` em `~/.claude/skills/`. Se ausentes, oferecer
criá-las a partir das especificações dos Componentes 2.

### Passo 6 — Commit inicial

Commitar a estrutura. A partir deste ponto a memória acompanha o repositório.

A skill não é reinvocada nas sessões seguintes — o trabalho recorrente roda nos quatro
componentes.

---

## Componente 1 — Memória versionada

Estado do projeto mantido em arquivos markdown, **um fato por arquivo**, com frontmatter.
Durável, versionável e legível por qualquer agente, sem dependência de memória proprietária.

### Formato

```markdown
---
name: <slug-kebab-case>
description: <resumo de uma linha — usado para avaliar relevância na recuperação>
metadata:
  type: project | feedback | reference | user
---

<O fato. Para feedback/project, seguir com linhas **Why:** e **How to apply:**.
Referenciar memórias relacionadas com [[outro-slug]].>
```

**Tipos:**
- `project` — trabalho em andamento, metas, restrições não deriváveis dos artefatos/histórico.
- `feedback` — orientação recorrente sobre o método de trabalho; incluir a justificativa.
- `reference` — ponteiros para recursos externos (URLs, dashboards, identificadores).
- `user` — perfil e preferências do usuário.

**Higiene:**
- Datas relativas convertidas em absolutas.
- Não duplicar o que os artefatos, o histórico de versão ou o README já registram.
- Antes de criar, localizar arquivo existente sobre o tema e atualizá-lo.
- Remover memórias invalidadas.
- Cada arquivo recebe uma linha em `MEMORY.md`: `- [Título](arquivo.md) — referência curta`.

### `project_state.md`

Documento vivo, atualizado a cada `/wrapup`. Seções recomendadas:
- **Estado atual** — capacidades correntes do projeto; ambiente de produção/entrega; branch ativa.
- **Componentes implementados** — com referências de arquivo quando aplicável.
- **Backlog priorizado** — tabela `ID | item | status`.
- **Próximos passos** — ordenados por valor.
- **Decisões** — escolha e justificativa.

---

## Componente 2 — Ciclo de sessão

### `/resume` (início)

1. **Sincronizar antes de ler a memória.** A memória é versionada; uma sessão remota pode
   tê-la atualizado. Ler antes de sincronizar surfa estado obsoleto.
   ```bash
   git pull --ff-only
   ```
   `--ff-only` é obrigatório: havendo commits locais não enviados, divergência ou árvore
   suja, o pull aborta sem alterações. Registrar a ocorrência e prosseguir com o estado
   local; não forçar, mesclar ou empilhar (stash) automaticamente.
2. Ler `MEMORY.md` e `project_state.md`.
3. Coletar estado do versionamento (`git log --oneline -8`, `git status`, `git stash list`).
4. Verificar planos ativos em `.claude/docs/plans/`.
5. Emitir relatório conciso: estado atual, trabalho recente, itens abertos, riscos, próxima ação.

### `/wrapup` (término)

1. Resumir o trabalho da sessão.
2. Registrar decisões e justificativas na memória (`feedback`/`project`).
3. Atualizar itens abertos e próximos passos em `project_state.md`.
4. Atualizar o índice `MEMORY.md`.
5. Commitar a memória junto ao trabalho.

Sem acesso às skills (ex.: agente remoto), atualizar `project_state.md` e `MEMORY.md`
manualmente no término. A continuidade depende disso.

---

## Componente 3 — Regras de trabalho

Registradas em `CLAUDE.md`; governam a atuação do agente:

- **Escopo controlado:** não adicionar fora do plano sem confirmação. Item novo — entender o
  pedido e oferecer 2–3 opções de implementação quando houver trade-off relevante.
- **Incrementos pequenos e revisáveis:** aguardar aprovação antes de gerar grandes volumes.
- **Justificar decisões relevantes.**
- **Verificação após cada mudança:** testes para software; validação equivalente em outros
  domínios (lint, build, checagem de dados, revisão de prova).
- **Planos completos para mudanças grandes**, em `.claude/docs/plans/`.
- **Manter `.claude/docs/` organizado** conforme o projeto evolui.
- **Idioma de trabalho** definido explicitamente.

---

## Componente 4 — Controle de versão

- **Uma branch por unidade de trabalho.** Criar branch a partir da base antes de iniciar →
  trabalhar → integrar (PR/merge). Não commitar trabalho de feature na branch base.
- **Convenção de nome única e consistente** (ex.: `feat/<id-ou-descrição>`).
- **Commit/push somente quando solicitado.** Estando na branch base, ramificar primeiro.
- **Planos em `.claude/docs/plans/` (datados); specs em `.claude/docs/specs/`.** Mudança
  grande inicia por plano escrito e aprovado antes da execução.

---

## Template: CLAUDE.md

```markdown
# Contexto do projeto — <Nome>

<1–2 linhas: o que é, domínio/stack, objetivo.>

## Início de sessão (LEIA PRIMEIRO)
Ao iniciar qualquer sessão, ler `.claude/memory/MEMORY.md` — índice do contexto vivo. A
partir dele, navegar pelos arquivos de memória relevantes em `.claude/memory/`.

## Regras de trabalho
- Escopo controlado: não adicionar fora do plano sem confirmação.
- Incrementos pequenos e revisáveis; aguardar aprovação antes de grandes volumes.
- Justificar decisões relevantes.
- Verificação após cada mudança.
- Item novo: entender o pedido e oferecer 2–3 opções quando houver trade-off.
- Planos completos para mudanças grandes, em `.claude/docs/`.
- Idioma: <definir>.

## Controle de versão
- Uma branch por unidade de trabalho (base: `<branch>`). Padrão de nome: `<convenção>`.
- Commit/push somente quando solicitado.

## Estrutura (referência rápida)
<pontos de entrada, componentes principais, entrega/deploy — o mínimo para navegar rápido.>
```

## Template: MEMORY.md

```markdown
# Memory Index

## Estado do projeto
- [Estado do projeto](project_state.md) — capacidades, infraestrutura, próximos passos

## Feedback (comportamento recorrente)
<!-- - [Título](feedback_x.md) — referência curta -->

## Convenções e problemas conhecidos
<!-- - [Título](project_x.md) — referência curta -->
```

## Template: project_state.md

```markdown
---
name: project-state
description: Estado atual do projeto — capacidades, estrutura, backlog, próximos passos
metadata:
  type: project
---

<1 linha: ambiente de execução/entrega, branch base, processo de integração.>

## Estado atual
<capacidades correntes.>

## Componentes implementados
<lista, com referências de arquivo quando aplicável.>

## Backlog priorizado
| ID | Item | Status |
|---|---|---|

## Próximos passos
<ordenados por valor.>

## Decisões
<escolha e justificativa.>
```

---

## Princípio-guia

Qualquer agente, em qualquer máquina, retoma o projeto com o contexto completo via
sincronização do repositório; cada sessão deixa o projeto mais legível do que o encontrou.
Memória no repositório, não na ferramenta. Decisões com justificativa registrada. Mudanças
pequenas e rastreáveis.
