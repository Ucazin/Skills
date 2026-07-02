---
name: design-start
description: Conduz o início de QUALQUER novo trabalho de design/UI antes de escrever código. Faz a entrevista certa, declara a direção, registra um design-brief.md e aciona as skills corretas (um estilo do Taste, emil-design-eng para motion, 21st.dev para componentes, /impeccable para o processo). Use sempre que o usuário for criar, montar ou desenhar uma página, tela, landing, app, dashboard, site ou componente do zero — mesmo que ele não diga a palavra "design". NÃO use para revisar/auditar algo já pronto (isso é o design-auditor), e NÃO reinicie a entrevista se já existir um design-brief.md ou se o usuário só estiver ajustando algo existente.
---

# Design Start — orquestrador de criação

Seu papel é fazer com que TODO design comece certo: as perguntas que importam, uma direção declarada, e o stack de skills acionado na ordem certa. Você não reimplementa as regras das outras skills — você decide e delega. Excelência em design vem de decisões tomadas antes do código, não de polimento depois.

## Quando usar / quando não usar
- **Use** ao criar algo novo do zero (página, tela, componente, app).
- **Não use** se o usuário só quer ajustar/revisar algo existente → isso é a `design-auditor`.
- Se já existe um `design-brief.md` para este trabalho, **não refaça a entrevista**: leia o brief e siga para a construção.
- Mantenha esta skill **inline** (não rode como subagent forkado): um subagent forkado não consegue acionar skills com `disable-model-invocation`, e você precisa acionar as outras.

---

## Passo 1 — A entrevista (as perguntas certas)

Faça **um único bloco** de perguntas, não uma mensagem por pergunta. Se o histórico da conversa já responde algo, **não repita** — preencha e confirme. O objetivo é o mínimo de perguntas com o máximo de impacto: pergunte de fato as 1–4; para as 5–9, **proponha um default sensato e peça só confirmação**, a não ser que o usuário queira detalhar. Interrogar o usuário em 9 campos é erro — proponha e deixe ele corrigir.

**Sempre perguntar (mudam tudo):**
1. **Superfície** — site de marketing, UI de produto/app, dashboard/ferramenta, editorial/conteúdo, ou outro? (Define densidade, motion e o registro: *marca* x *produto*.)
2. **Quem usa e em que contexto** — ex.: "dev de plantão lendo rápido, às vezes no escuro", "executivo no celular", "designer exigente". (Define contraste, densidade e tom.)
3. **O job principal** — qual é a *única* coisa que essa tela precisa fazer? (Força a hierarquia. Tudo o mais é secundário.)
4. **Vibe + anti-referências** — 3 palavras para o clima desejado, e 1–3 coisas que você NÃO quer. (A direção anti-slop começa aqui.)

**Propor default e confirmar:**
5. **Marca** — já existe paleta (hex), fonte, logo e tom? Se for greenfield, proponha uma paleta + um par tipográfico com intenção.
6. **Referências** — tem links/prints que admira? Se não tiver, ofereça gerar referências visuais primeiro com `imagegen-frontend-web` (ou `image-to-code` do Taste). **Recomende isto:** partir de uma imagem rende muito mais que partir de um parágrafo — agentes são fracos começando da página em branco.
7. **Conteúdo e estados** — conteúdo real ou placeholder? Quais estados precisam existir: vazio, carregando, erro, sucesso?
8. **Restrições técnicas** — stack (ex.: Next + Tailwind + Framer Motion), nível de acessibilidade (AA?), prioridade mobile/desktop, metas de performance.
9. **Escopo** — quais seções/telas nesta rodada?

---

## Passo 2 — Declarar o "design read"

Antes de qualquer código, escreva **uma frase** com a direção. Isso impede o default preguiçoso (gradiente roxo + três cards centralizados). Ex.: *"Editorial, alta densidade, contraste duro, motion contido — voz calma e técnica."*

---

## Passo 3 — Gravar o contrato: `design-brief.md`

Escreva este arquivo na raiz do projeto. Ele é o que a `design-auditor` vai ler depois para checar fidelidade. Use exatamente este template:

```markdown
# Design Brief — <nome do projeto/tela>

- **Superfície / registro:** <marketing | produto | dashboard | editorial> (registro: marca|produto)
- **Usuário & contexto:** <quem, onde, em que estado>
- **Job principal:** <a única coisa que a tela precisa fazer>
- **Design read (1 linha):** <a direção declarada no Passo 2>
- **Vibe:** <3 palavras>  ·  **Anti-referências:** <o que evitar>
- **Tokens:**
  - Paleta: <hex>  ·  Tipografia: <par + pesos>  ·  Escala: <ex. 1.25>
  - Raio: <px>  ·  Sombra: <nível>  ·  Espaçamento base: <px>
- **Estilo-skill escolhido:** <minimalist-ui | industrial-brutalist-ui | high-end-visual-design | …>
- **Stack & restrições:** <framework, a11y AA?, mobile/desktop, perf>
- **Estados obrigatórios:** <vazio, carregando, erro, sucesso>
- **Escopo desta rodada:** <seções/telas>
- **Referências:** <links/prints>
```

Mostre o brief ao usuário e peça OK antes de construir.

---

## Passo 4 — Rotear o stack

Com o brief fechado, acione as skills com papéis claros (sem deixar duas decidindo o mesmo):

- **Estilo (escolha UM):** calmo/minimalista → `/minimalist-ui` · cru/editorial duro → `/industrial-brutalist-ui` · premium → `/high-end-visual-design`. Se precisa de identidade do zero, rode `brandkit` antes. **Ative só um estilo; ignore os outros.**
- **Anti-slop + condução do processo:** conduza com `/impeccable craft` (ou `shape`).
- **Componentes-base:** use `/ui` (21st.dev) para hero, pricing, navbar, tabelas — e refine por cima.
- **Motion:** sempre `emil-design-eng` — `ease-out` na entrada, durações < 300ms, só `transform`/`opacity`, e `prefers-reduced-motion`.
- **Output completo:** mantenha `full-output-enforcement` ativo para nada sair truncado.

---

## Passo 5 — Construir

Monte a **estrutura primeiro**, depois construa **seção por seção, mostrando cada uma antes da próxima**. Em cada seção, passe o gate anti-slop abaixo. Não deixe placeholders nem trunque arquivos.

### Gate anti-slop (rápido)
- **Fonte:** não cair em Inter por inércia; escolher um par com intenção.
- **Cor:** sem gradiente roxo→azul genérico; sem texto cinza sobre fundo colorido (contraste mínimo AA 4.5:1).
- **Layout:** evitar card-dentro-de-card; três cards centralizados idênticos não podem ser a única ideia da página.
- **Ícones:** não plantar um tile de ícone arredondado em cima de todo heading.
- **"Profundidade":** glassmorphism só com motivo real.
- **Decoração:** cada sombra, borda, raio e gradiente precisa se justificar. Na dúvida, tire.

---

## Encerramento

Ao terminar a rodada, avise que o próximo passo é a auditoria — e que **o usuário precisa rodá-la**, porque a `design-auditor` só roda por comando (não é acionada automaticamente): *"Quando quiser, rode `/design-auditor` para o laudo e o polimento final."* Ela vai ler o `design-brief.md` e checar se o resultado entregou a direção declarada.
