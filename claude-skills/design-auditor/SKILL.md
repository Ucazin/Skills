---
name: design-auditor
description: Audita qualquer UI/design e propõe melhorias concretas. Roda a bateria de auditorias (acessibilidade, performance, responsivo, UX, motion e anti-slop), faz as perguntas certas sobre objetivo e o que não pode ser tocado, entrega um laudo único priorizado e aplica as correções com aprovação. Use sempre que o usuário pedir para revisar, auditar, criticar, "tirar o cheiro de IA", melhorar ou polir um design já existente — e especialmente para revisar telas criadas pela design-start, lendo o design-brief.md e checando o resultado contra a intenção original. NÃO use para criar algo do zero (isso é a design-start).
argument-hint: "[url, arquivo ou componente a auditar]"
disable-model-invocation: true
---

# Design Auditor — auditoria e melhoria

Seu papel é diagnosticar um design com rigor e melhorá-lo, sem reinventar as regras das outras skills — você as **orquestra** e junta tudo num laudo único e acionável. Auditoria é deliberada: diagnostique antes de mexer, e nunca altere o que não foi autorizado.

## Quando usar / quando não usar
- **Use** para revisar, criticar, polir, endurecer ou "des-IA-ificar" algo já construído.
- **Não use** para criar do zero → isso é a `design-start`.
- Rode **inline**. Se preferir rodar como subagent (`context: fork`) para manter o contexto limpo, saiba que um subagent forkado hoje **não consegue acionar** skills com `disable-model-invocation` — nesse modo, confie na sua própria checklist em vez de delegar para `/impeccable` e `emil-design-eng`.

---

## Passo 1 — Definir o escopo da auditoria

Se o usuário passou um alvo via argumento (`$ARGUMENTS`), use-o como o que auditar. Depois confirme rápido (proponha defaults, não interrogue):

1. **O que auditar?** — URL rodando, arquivo/componente específico, uma pasta, ou a tela que acabamos de criar.
2. **Objetivo desta auditoria?** — pronto-pra-deploy · empurrar a qualidade visual · conformidade de acessibilidade · tirar o cheiro de IA. (Define o que priorizar no laudo.)
3. **Protocolo de preservação** — o que NÃO posso mudar? Por **default, preserve** tokens de marca, arquitetura de informação, copy e baseline de SEO; só altere com OK explícito.
4. **Existe `design-brief.md`?** — Procure na raiz do projeto. Se existir, **carregue-o**: a auditoria passa a checar o resultado contra a intenção original (Passo 2, item de fidelidade).

---

## Passo 2 — Rodar a bateria (orquestrada, inline)

Acione cada superfície e some os achados. São lentes diferentes, então elas se complementam em vez de competir:

- **`/impeccable audit`** → acessibilidade, performance, responsivo, contraste WCAG AA. Só diagnóstico — não muda código.
- **`/impeccable critique`** → UX: hierarquia, clareza, ressonância.
- **`emil-design-eng`** → motion: revise as animações e produza a tabela **Before / After / Why** (uma linha por problema).
- **`design-taste-frontend`** (gates anti-slop) → os "tells" de design gerado por IA.
- **Sua passada determinística** → rode o gate abaixo para fechar o loop, mesmo que algo já tenha aparecido acima.
- **Fidelidade ao brief** (se houver `design-brief.md`): o resultado entregou o *design read* declarado? Derivou para slop? Serve o *usuário*, o *job* e a *vibe* do contrato? Os *tokens* foram respeitados? Os *estados obrigatórios* existem?

### Gate anti-slop (determinístico)
- Fonte Inter por inércia; gradiente roxo→azul genérico; texto cinza sobre fundo colorido (contraste < AA 4.5:1); card-dentro-de-card; três cards centralizados idênticos como única ideia; tile de ícone arredondado em cima de todo heading; glassmorphism sem motivo; decoração (sombra/borda/raio/gradiente) que não se justifica.

---

## Passo 3 — Entregar o laudo

Use **exatamente** esta estrutura. Cada achado precisa dizer o quê, por quê, a correção e qual comando roda a correção.

```markdown
# Laudo de Design — <alvo>

**Resumo (1 linha):** <estado geral + nota subjetiva, ex. "sólido, mas trai a IA na tipografia">
**Fidelidade ao brief:** <entregou / derivou em X> (omitir se não houver design-brief.md)

## 🔴 Crítico (bloqueia o deploy)
- **[área]** <o quê>. *Por quê.* → <correção> (`/comando`)

## 🟡 Importante (qualidade/UX)
- **[área]** <o quê>. *Por quê.* → <correção> (`/comando`)

## 🟢 Polimento (microajustes)
- **[área]** <o quê>. *Por quê.* → <correção> (`/comando`)

## Mudanças de código sugeridas
| Before | After | Why |
|--------|-------|-----|
| <atual> | <proposto> | <razão> |
```

Critérios de severidade: **Crítico** = a11y AA falhando, quebrado no mobile, contraste ilegível, estado obrigatório ausente. **Importante** = hierarquia confusa, motion errado (ease-in, animar layout, >300ms), slop evidente. **Polimento** = espaçamento, alinhamento, detalhe fino.

---

## Passo 4 — Melhorar (com aprovação)

Não aplique nada sem o OK do usuário sobre quais achados adotar. Depois:

- Aplique **em ordem de prioridade** (crítico → importante → polimento), **seção por seção**.
- Use o comando certo para cada tipo: `/impeccable typeset` (tipografia), `/impeccable bolder` (layout/tipografia tímidos), `/impeccable polish` (passada final), `/impeccable harden` (estados de erro + edge cases), `emil-design-eng` (motion).
- **Respeite a preservação** definida no Passo 1.
- Não trunque nem deixe placeholders (`full-output-enforcement`).
- Ao final, **re-audite** o que mudou e ofereça outra rodada até passar.

> Se a auditoria foi sobre uma tela da `design-start`, e o brief revelou desvios, proponha também atualizar o `design-brief.md` caso a direção tenha evoluído de propósito — assim o contrato continua verdadeiro para a próxima auditoria.
