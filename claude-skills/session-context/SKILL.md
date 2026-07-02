---
name: session-context
description: Gerencia continuidade entre sessões do Claude Code mantendo um CLAUDE.md vivo na raiz do projeto. Use SEMPRE no INÍCIO da sessão (modo `start`) para reconstituir contexto — onde paramos, decisões tomadas, próximos passos, bugs conhecidos — e SEMPRE no FIM da sessão (modo `end`) para registrar o que foi feito, decisões novas, próximos passos e ideias. Dispare quando o usuário disser "começar sessão", "retomar projeto", "onde paramos", "fim de sessão", "salvar contexto", "atualizar CLAUDE.md", "registrar progresso", ou quando uma nova sessão iniciar num projeto que já tenha CLAUDE.md, ou quando o usuário sinalizar que vai encerrar o trabalho. Se o CLAUDE.md ainda não existir, cria um do zero com a estrutura padrão. O usuário fala português brasileiro — comunique-se em PT-BR.
---

# session-context

Mantém um arquivo `CLAUDE.md` na raiz do projeto atual servindo como memória externa entre sessões. O CLAUDE.md descreve **o projeto** e seu estado vivo (não a stack global do usuário — isso fica em `~/.claude/CLAUDE.md`).

## Modos de operação

A skill tem três modos. Identifique qual aplicar pelo contexto:

| Sinal do usuário | Modo |
|---|---|
| "começar", "retomar", "onde paramos", início de uma sessão num projeto conhecido | `start` |
| "fim de sessão", "salvar contexto", "atualizar antes de fechar", encerramento de trabalho | `end` |
| Não existe `CLAUDE.md` no projeto e usuário quer começar a usar a skill | `init` |

Se o usuário só disse "rode a session-context", pergunte qual modo — não assuma.

## Detecção: projeto multi-terminal?

**Antes de executar qualquer modo**, verifique se o projeto é multi-terminal:

1. Existe `STATUS.md` na raiz do projeto? → **SIM, é multi-terminal.** Ative os passos extras marcados `[multi-terminal]` em cada modo.
2. Existe `docs/SYNC-PROTOCOL.md`? → confirma multi-terminal.
3. cwd contém `-fe` ou outro sufixo de worktree? → é o terminal secundário.

Quando multi-terminal, **identifique qual terminal você é** olhando para o cwd:
- cwd sem sufixo (ex.: `consigocred-v2\`) → terminal principal (geralmente Backend / Lane A)
- cwd com sufixo (ex.: `consigocred-v2-fe\`) → worktree secundário (geralmente Frontend / Lane B)

Se o projeto define mapeamento próprio em `docs/SYNC-PROTOCOL.md`, siga-o.

---

## Modo `start` — Início de sessão

**Objetivo:** carregar contexto suficiente pra continuar de onde parou sem reler o projeto inteiro.

### Passos

1. **Localize o CLAUDE.md do projeto.** Procure na raiz do diretório de trabalho atual (`./CLAUDE.md`). NÃO confunda com `~/.claude/CLAUDE.md` (global do usuário) — são arquivos diferentes.

2. **Se não existir**, rode o modo `init` (ver abaixo) ou pergunte ao usuário se ele quer criar agora.

3. **Leia o CLAUDE.md inteiro** com a tool Read.

4. **[multi-terminal] Se `STATUS.md` existe**, leia também:
   - `STATUS.md` (raiz) — estado vivo das duas lanes
   - `docs/SYNC-PROTOCOL.md` se existir — regras de coordenação
   - O CLAUDE.md scoped da sua lane (ex.: `apps/backend/CLAUDE.md` se você é Terminal A, `apps/frontend/CLAUDE.md` se é Terminal B)
   - Faça `git pull --rebase` (ou avise usuário se houver conflito) antes de apresentar briefing — você precisa do estado mais recente das duas lanes.

5. **Apresente um briefing curto** ao usuário com:
   - Nome do projeto e objetivo (1 linha)
   - **[multi-terminal] Qual terminal você é** (Lane A ou Lane B, identificado pelo cwd)
   - Status atual (1-2 linhas)
   - **[multi-terminal] Estado da SUA lane** (em andamento, próximo passo, bloqueios)
   - **[multi-terminal] Estado da OUTRA lane** (1 linha — para você saber se está bloqueando o outro)
   - Última sessão registrada (data + 1 linha de resumo)
   - Próximos passos definidos (até 3 bullets)
   - Bugs/bloqueios conhecidos, se houver
   - Pergunta final: "Quer seguir pelos próximos passos definidos ou tem outra direção?"

6. **Verifique se o estado registrado bate com a realidade.** Antes de recomendar algo do CLAUDE.md, confira rapidamente se o arquivo/feature mencionado ainda existe (Glob ou Read). Memória escrita pode estar desatualizada — o código é a fonte da verdade.

7. **[multi-terminal] Lembre o usuário do protocolo:** uma linha curta no fim do briefing. Ex.: "Vou atualizar `STATUS.md` a cada bloco concluído, conforme o SYNC-PROTOCOL."

### Formato do briefing (exemplo)

```
**Site mamãe** — site institucional para a mãe do Lucca.

**Status:** scaffold Next.js feito, hero + sobre prontos, falta página de contato.
**Última sessão (2026-05-15):** implementado hero com Framer Motion, ajustado spacing mobile.
**Próximos passos:**
1. Página de contato com formulário (WhatsApp + email)
2. Section "Galeria de fotos"
3. Deploy preview na Vercel

**Bloqueios:** nenhum.

Quer seguir pelo passo 1 ou tem outra direção?
```

Mantenha enxuto. Se o usuário pedir mais detalhe, mostre a seção completa.

---

## Modo `end` — Fim de sessão

**Objetivo:** consolidar o trabalho da sessão no CLAUDE.md pra próxima sessão começar bem.

### Passos

1. **Reveja o histórico da sessão atual.** O que foi de fato feito (arquivos criados/editados, decisões tomadas, problemas resolvidos, bloqueios descobertos)?

2. **Leia o CLAUDE.md atual** pra entender o estado registrado antes da atualização.

3. **[multi-terminal] Leia também `STATUS.md` e o CLAUDE.md scoped da sua lane** para entender o estado vivo das duas lanes antes de atualizar.

4. **Atualize as seções relevantes do CLAUDE.md.** Não reescreva o arquivo do zero — edite cirurgicamente:
   - **Status atual:** atualize pra refletir onde o projeto está agora
   - **Próximos passos:** remova o que foi concluído, adicione o que surgiu
   - **Decisões técnicas:** registre escolhas tomadas com motivo (não apenas "o quê", o "porquê")
   - **Histórico de sessões:** adicione uma entrada no topo da lista com data, resumo de 1-3 linhas, arquivos principais tocados
   - **Bugs/pendências:** atualize (resolva o que foi consertado, adicione o que surgiu)
   - **Ideias / parking lot:** adicione coisas mencionadas mas não priorizadas

5. **[multi-terminal] Atualize `STATUS.md`** — apenas a SUA seção (Lane A ou Lane B):
   - Mova itens concluídos para "Concluído nesta onda"
   - Atualize "Em andamento agora" (vazio se você está pausando)
   - Atualize "Próximo passo"
   - Registre bloqueios em "Bloqueios / aguardando outro terminal"
   - Se solicitou endpoints novos do outro terminal, registre na tabela "Endpoints solicitados"
   - Se implementou endpoints que o outro pediu, mova para "Endpoints implementados, aguardando integração"
   - Se adicionou dependências, anote em "Dependências instaladas nesta sessão"
   - **NUNCA edite a seção do outro terminal.** Você só lê.
   - Atualize o timestamp "Última atualização" no topo.

6. **[multi-terminal] Se houve decisão arquitetural durável**, registre em `docs/DECISIONS.md` como ADR (formato definido no template do projeto).

7. **[multi-terminal] Se descobriu termo de domínio novo**, adicione em `docs/DOMAIN.md`.

8. **Use a data atual** (formato `YYYY-MM-DD`) — não datas relativas. Se incerto, pergunte ou consulte `currentDate` no contexto do sistema.

9. **Mostre ao usuário um resumo do que você atualizou** (não o diff inteiro — só os bullets que mudaram, separando o que mudou em CLAUDE.md vs STATUS.md vs ADR). Pergunte se algo está faltando ou se ele quer ajustar algo.

10. **[multi-terminal] Lembre o usuário** se deve avisar o outro terminal de algo (ex.: "Terminal B vai precisar puxar — eu mudei o contrato em `openapi.yaml`").

### Princípios de escrita do log

- **Por que > o quê.** "Escolhemos Server Components em vez de Client porque a página é majoritariamente estática" vale mais que "implementado com Server Components".
- **Específico > genérico.** "Bug: form de contato não envia em Safari iOS 17 (event handler perde foco)" > "Bug no form".
- **Datado.** Toda entrada de histórico e decisão importante leva data.
- **Curto.** Cada seção é um snapshot. Se passar de ~10 linhas por seção, refatore ou mova pra um arquivo separado (ex: `DECISIONS.md`).

---

## Modo `init` — Criar CLAUDE.md do zero

Quando o projeto não tem CLAUDE.md ainda.

### Passos

1. **Colete informações mínimas.** Pergunte ao usuário (uma pergunta por vez ou em bloco com AskUserQuestion):
   - Nome do projeto
   - Objetivo em uma frase
   - Stack (ou "indefinido")
   - Status atual (greenfield / em andamento / refactor / etc)

2. **Escreva o CLAUDE.md usando o template padrão** (ver abaixo). Preencha o que souber, deixe placeholders explícitos no que não souber (`_a definir_`).

3. **Avise o usuário** que o arquivo foi criado e que daqui pra frente as próximas sessões vão usá-lo como ponto de partida.

---

## Template padrão do CLAUDE.md

Use este template como esqueleto inicial. As seções são fixas — mantenha-as iguais entre projetos pra que futuras sessões saibam onde procurar cada coisa.

```markdown
# {Nome do Projeto}

> {Objetivo em uma frase}

## Status atual

{1-3 linhas: onde o projeto está hoje. Atualize a cada `end`.}

## Stack

- Framework: {…}
- Hospedagem: {…}
- Banco / Auth / Pagamentos: {…}
- {Outras peças relevantes}

> Defaults globais (Next.js + Tailwind + shadcn/ui + pnpm + TS + Vercel) aplicam quando não especificado.

## Roadmap / próximos passos

1. {Próxima coisa a fazer}
2. {Depois disso}
3. {Depois}

## Decisões técnicas

- **{YYYY-MM-DD} — {Tópico}:** {decisão tomada} — **Por quê:** {motivo}

## Bugs conhecidos / pendências

- [ ] {descrição clara do problema, onde aparece, possível causa}

## Ideias / parking lot

- {ideias que surgiram mas não são prioridade agora}

## Histórico de sessões

### {YYYY-MM-DD}
- {O que foi feito — 1-3 bullets}
- Arquivos principais: `path/to/file.tsx`, `…`
- Decisões: {referência se houver}

---

## Convenções deste projeto

{Adicionar conforme o projeto crescer. Padrões de código, naming, estrutura de pastas específica.}

## Como rodar

```bash
{comandos de dev / build / test}
```
```

---

## O que NÃO fazer

- **Não duplique o que já está no `~/.claude/CLAUDE.md` global.** A skill registra o que é específico do projeto. Stack default global, ferramentas pessoais (RTK, AI Design OS), preferências de comunicação — tudo isso já vive globalmente.
- **Não invente datas.** Use a data real (sistema fornece `currentDate`).
- **Não apague histórico.** Sessões antigas continuam no `Histórico de sessões`. Se ficar muito longo (>30 entradas), compacte as mais antigas em um resumo agregado ("até 2026-04: scaffold inicial, hero, sobre"), mas nunca delete sem registrar.
- **Não escreva narrativa.** O CLAUDE.md é referência, não diário. Bullets, datas, fatos.
- **Não confunda com a memória do Claude Code** (`~/.claude/projects/.../memory/`). Aquilo é controlado pelo sistema de auto-memory. O CLAUDE.md desta skill é um arquivo no projeto, versionado junto com o código.

---

## Caso de ambiguidade

Se você não souber se é `start` ou `end`, ou se o usuário pediu algo a meio caminho ("revise o CLAUDE.md", "atualiza esse arquivo"), pergunte qual ação quer antes de mexer. Edição cega no CLAUDE.md pode apagar contexto importante.

---

## Multi-terminal — instruções permanentes

Esta seção vale **toda vez que o projeto for multi-terminal** (detectado pela presença de `STATUS.md` na raiz). Aplica-se a TODA sessão Claude trabalhando em qualquer terminal, hoje ou daqui a meses.

### Identificação automática

Você descobre qual terminal você é olhando para o cwd:

| Padrão de cwd | Identificação |
|---|---|
| cwd termina em `<projeto>\` (sem sufixo) | Terminal principal / Lane A (geralmente backend) |
| cwd termina em `<projeto>-fe\` | Terminal secundário / Lane B (geralmente frontend) |
| Outro sufixo de worktree | Consulte `docs/SYNC-PROTOCOL.md` do projeto para o mapeamento real |

Se o projeto tem `docs/SYNC-PROTOCOL.md`, ele é a fonte da verdade — sobrescreve o padrão acima.

### Ciclo de atualização (DURANTE o trabalho, fora dos modos start/end)

Sempre que concluir um bloco coerente de trabalho (~30-60min OU quando uma tarefa fecha), o agente deve **automaticamente**:

1. Atualizar a SUA seção de `STATUS.md` (mover items, atualizar próximo passo).
2. Se mudou contrato de API, atualizar `apps/backend/openapi.yaml` e anotar em `STATUS.md`.
3. Commit atômico incluindo `STATUS.md` na mesma transação que o código relacionado.
4. **NÃO** push sem autorização explícita do usuário (a menos que o `CLAUDE.md` do projeto diga o contrário).

Essa instrução é parte do sync protocol — toda sessão multi-terminal deve segui-la mesmo sem rodar `session-context end` formalmente.

### O que a skill garante quando rodada num projeto multi-terminal

| Modo | O que faz extra |
|---|---|
| `start` | Lê `STATUS.md` + scoped CLAUDE.md. Apresenta estado das DUAS lanes. Lembra do protocolo. |
| `end` | Atualiza CLAUDE.md raiz **E** a SUA seção em `STATUS.md`. Avisa se outro terminal precisa puxar. |
| `init` | Pergunta ao usuário se quer scaffold multi-terminal. Se sim, gera `STATUS.md` + `docs/SYNC-PROTOCOL.md` + CLAUDE.md scoped em cada `apps/<lane>/`. |

### Scaffold multi-terminal no modo `init` (quando aplicável)

Se no `init` o usuário sinalizar que o projeto vai usar 2+ terminais coordenados (worktrees, multi-lane), gere também:

1. **`STATUS.md`** na raiz com seções para cada lane (template em `docs/SYNC-PROTOCOL.md` do projeto OU template genérico abaixo).
2. **`docs/SYNC-PROTOCOL.md`** com identificação dos terminais, regras duras, checklists.
3. **`apps/<lane>/CLAUDE.md`** scoped por lane, com convenções específicas.
4. **`docs/ARCHITECTURE.md`** e **`docs/DECISIONS.md`** como esqueletos.

Mantenha o template genérico se o projeto não definiu um próprio. Se já tem `docs/SYNC-PROTOCOL.md`, deixe ele intocado e siga o que ele define.

### Princípios não-negociáveis multi-terminal

- **Nunca apague seção do outro terminal em `STATUS.md`.** Só lê.
- **Nunca edite arquivos fora do escopo da sua lane** (definido no scoped CLAUDE.md).
- **`STATUS.md` é a fonte de verdade entre sessões.** Memória do Claude desaparece; o repo persiste.
- **Toda decisão durável vai para `docs/DECISIONS.md`.** Não enterre em CLAUDE.md raiz.
