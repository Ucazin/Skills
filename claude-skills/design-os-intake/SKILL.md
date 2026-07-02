---
name: design-os-intake
description: Roteiro de classificação e brief para qualquer interface web (LP, sales page, dashboard, e-commerce, checkout, blog, docs, auth, onboarding, etc). Use SEMPRE como primeiro passo quando o usuário pedir uma UI nova. Faz perguntas estruturadas em fases para que o design-architect saiba exatamente o que construir antes de escolher componentes.
---

# Master Intake Script — AI Design OS

## Como o agente usa esta skill

Quando o `design-architect` for invocado para criar/editar uma interface, ele DEVE seguir este script antes de qualquer implementação. O fluxo:

1. **Lê o brief inicial** que o usuário mandou
2. **Classifica preliminarmente** o tipo (Fase 0)
3. **Envia em UMA mensagem** o seguinte conjunto:
   - Fase 1.0 (Core Universal — sempre)
   - Fase 1.X (Família correspondente ao tipo)
   - Fase 2 (Restrições técnicas)
   - Resumo prévio com "Confirma?" (Fase 3)
4. **Aguarda resposta** do usuário (modo "tudo numa mensagem só")
5. **Confirma** dúvidas residuais antes de implementar (regra: nunca assumir defaults silenciosamente em ambiguidade real)

> **Regra dura inviolável:** TODA interface criada deve funcionar em mobile (320-640px), tablet (640-1024px) e desktop (≥1024px). Mobile não é "se sobrar tempo" — é critério de aceite.

---

## FASE 0 — CLASSIFICAÇÃO UNIVERSAL

```
   FAMÍLIA M (Marketing / Conversão)
   ┌────┬──────────────────────────────┬───────────────────────────────┐
   │ M1 │ Landing Page                 │ explicar + capturar lead/demo │
   │ M2 │ Sales Page / VSL             │ longa, persuasão, oferta única│
   │ M3 │ Pricing page (standalone)    │ planos, comparação            │
   │ M4 │ Waitlist / Pre-launch        │ valida interesse              │
   │ M5 │ Event / Webinar / Workshop   │ inscrição, agenda, speakers   │
   │ M6 │ Course sales (página venda)  │ pitch + módulos + bônus       │
   │ M7 │ Membership sales             │ pitch da assinatura           │
   └────┴──────────────────────────────┴───────────────────────────────┘

   FAMÍLIA A (Aplicação / Operacional)
   ┌────┬──────────────────────────────┬───────────────────────────────┐
   │ A1 │ Dashboard / Painel           │ analytics, BI, admin, ops     │
   │ A2 │ SaaS App (área do produto)   │ feed, projects, tarefas       │
   │ A3 │ Settings / Account / Profile │ perfil, billing, integrações  │
   │ A4 │ Course / LMS (área aluno)    │ módulos, aulas, progresso     │
   │ A5 │ Community / Forum            │ threads, posts, reactions     │
   │ A6 │ Membership area (logado)     │ portal pago, conteúdo gated   │
   └────┴──────────────────────────────┴───────────────────────────────┘

   FAMÍLIA E (E-commerce)
   ┌────┬──────────────────────────────┬───────────────────────────────┐
   │ E1 │ Loja / Catálogo              │ home + listagem + filtros     │
   │ E2 │ Product page (PDP)           │ ficha de produto              │
   │ E3 │ Cart (carrinho)              │ revisar antes de pagar        │
   │ E4 │ Checkout                     │ pagamento + endereço          │
   └────┴──────────────────────────────┴───────────────────────────────┘

   FAMÍLIA C (Conteúdo / Informação)
   ┌────┬──────────────────────────────┬───────────────────────────────┐
   │ C1 │ Blog / Magazine              │ artigos, listagem, categorias │
   │ C2 │ Documentation / Help center  │ docs técnico, knowledge base  │
   │ C3 │ Portfolio / Showcase         │ agência, designer, foto       │
   │ C4 │ Página institucional         │ about, team, careers, press   │
   └────┴──────────────────────────────┴───────────────────────────────┘

   FAMÍLIA F (Fluxos / Auth)
   ┌────┬──────────────────────────────┬───────────────────────────────┐
   │ F1 │ Auth (login / signup)        │ entrada, recuperação          │
   │ F2 │ Onboarding                   │ primeiro uso, setup, tour     │
   └────┴──────────────────────────────┴───────────────────────────────┘
```

**Pergunta:** "Qual o código (M1, A2, E4, etc) ou descrição livre?"

---

## FASE 1.0 — CORE UNIVERSAL (sempre, qualquer família)

```
   ┌─ Q.U1 ─ Nicho / setor (frase curta) ─────────────────────────────────┐
   │ Ex: "SaaS de gestão financeira pra contadores autônomos"             │
   │     "loja de skincare D2C pra mulheres 25-40"                        │
   │     "comunidade paga de devs sêniores buscando recolocação"          │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.U2 ─ Público (3 campos) ──────────────────────────────────────────┐
   │ Persona ............ Ex: "contador autônomo, 35-50 anos"             │
   │ Nível técnico ...... [leigo] [médio] [técnico] [poweruser]           │
   │ Maturidade* ........ [1] não sabe que tem o problema                 │
   │                      [2] sabe mas não busca                          │
   │                      [3] busca solução ativamente                    │
   │                      [4] comparando opções                           │
   │   *só relevante para família M; em A/E/C/F é opcional                │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.U3 ─ Tom visual (1 principal + até 1 secundário) ─────────────────┐
   │  A. Profissional/Corporativo ──► Animate-UI clean + shadcn puro      │
   │  B. Moderno/Clean SaaS ────────► Animate-UI + ScrollX bento, tabs    │
   │  C. Premium/Luxo ──────────────► Animate-UI hero + ForgeUI shimmer   │
   │  D. Bold/Agressivo ────────────► VengeanceUI + ScrollX electric/bolt │
   │  E. Minimalista/Editorial ─────► shadcn puro, evita animação WebGL   │
   │  F. Tech/Futurista ────────────► ForgeUI cloudscape/cosmicrift +     │
   │                                  ScrollX cosmic-bg/beams/electric    │
   │  G. Playful/Colorido ──────────► ScrollX gravity, card-flip, dot-wave│
   │  H. Dark/Mysterious ───────────► ForgeUI vault-lock + ScrollX cosmic │
   │  I. Editorial-Luxury (e-com) ──► Animate-UI + shadcn carousel        │
   │  J. Utilitário/Direto (e-com) ─► shadcn puro, foco em densidade      │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.U4 ─ Tolerância a animação ───────────────────────────────────────┐
   │ [1] Mínima   ► 0 WebGL, sem framer pesado (acess+perf crítico)       │
   │ [2] Sutil ★  ► 1 WebGL acima da dobra max, transições leves          │
   │ [3] Rica     ► até 3 WebGL distribuídos, parallax permitido          │
   │ [4] Showcase ► motion-design firm: animação É o produto              │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.U5 ─ Idioma & Modo cor ───────────────────────────────────────────┐
   │ Idioma ........ [PT] [EN] [PT+EN] [outro: ___]                       │
   │ Modo cor ...... [light] [dark] [both] [auto]                         │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.U6 ─ Viewports alvo (REGRA DURA — todos os 3 ★ são obrigatórios) ─┐
   │ [✓] Mobile (320-640px) ★ não-negociável                              │
   │ [✓] Tablet (640-1024px) ★ não-negociável                             │
   │ [✓] Desktop (1024-1536px) ★ não-negociável                           │
   │ [ ] Wide (>1536px) — opt-in p/ dashboards densos                     │
   │ [ ] Ultrawide / 21:9 — raro, casos específicos                       │
   │                                                                      │
   │ Input principal mobile .... [touch ★] [stylus] [hardware kbd]        │
   │ Input principal desktop ... [mouse + kbd ★] [trackpad] [touch tablet]│
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 1.M — FAMÍLIA MARKETING / CONVERSÃO

> Aplica para: M1 LP, M2 Sales/VSL, M3 Pricing, M4 Waitlist, M5 Event, M6 Course-sales, M7 Membership-sales

```
   ┌─ Q.M1 ─ Sub-tipo de oferta (se M1 ou M2) ────────────────────────────┐
   │ A. SaaS B2B               F. Web3 / Cripto / DeFi                    │
   │ B. SaaS B2C / App         G. AI / ML product                         │
   │ C. Infoproduto / Curso    H. D2C / produto físico                    │
   │ D. Agência / Serviço      I. Coaching / mentoria                     │
   │ E. Local business (BR)    J. Outro: ___                              │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M2 ─ CTA principal ───────────────────────────────────────────────┐
   │ A. Agendar demo / call ........... ticket alto, B2B complexo         │
   │ B. Iniciar trial / teste grátis .. self-serve SaaS                   │
   │ C. Comprar (checkout direto) ..... infoproduto, e-commerce           │
   │ D. Capturar email / waitlist ..... pre-launch, newsletter            │
   │ E. Baixar (lead magnet, app) ..... ebook, app store                  │
   │ F. WhatsApp / contato direto ..... Brasil, serviços, alto valor      │
   │ G. Inscrever-se / Apply .......... programa, evento, vaga            │
   │ H. Ativar assinatura ............. membership, recorrência           │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M3 ─ Estrutura de oferta (M2/M6/M7) ──────────────────────────────┐
   │ Ticket ........... R$ ___ até R$ ___                                 │
   │ Vai ter VSL? ..... [sim — duração ___] [não]                         │
   │ Stack de oferta:                                                     │
   │   [ ] Oferta principal (sempre)                                      │
   │   [ ] Bônus 1, 2, 3...   (qtos? ___)                                 │
   │   [ ] Garantia ........... [7d] [15d] [30d] [90d] [outro]            │
   │   [ ] Urgência/escassez .. [vagas] [tempo] [bônus expirando] [não]   │
   │   [ ] Pricing breakdown .. ("vale R$ X, hoje R$ Y")                  │
   │   [ ] Order bump pós-CTA                                             │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M4 ─ Prova social disponível ─────────────────────────────────────┐
   │ [ ] Logos de clientes/parceiros                                      │
   │ [ ] Depoimentos / cases (qtos? ___)                                  │
   │ [ ] Números de impacto (R$/usuários/etc)                             │
   │ [ ] Selos / certificações / compliance                               │
   │ [ ] Mídia (revista, podcast, prêmio)                                 │
   │ [ ] Investidores / aceleradoras                                      │
   │ [ ] Autoridade do fundador (ex-X, autor de Y)                        │
   │ [ ] Resultados de alunos (transformação/before-after)                │
   │ [ ] Nada ainda → foco em método/processo                             │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M5 ─ Seções desejadas ────────────────────────────────────────────┐
   │ Diga "padrão" + sub-tipo, OU marque manualmente:                     │
   │                                                                      │
   │ ESSENCIAIS (sempre)                  OPCIONAIS                       │
   │ [✓] Hero                             [ ] Comparação vs concorrente   │
   │ [✓] CTA final                        [ ] Bento grid                  │
   │ [✓] Footer                           [ ] Demo / vídeo                │
   │                                      [ ] Stats / números             │
   │ RECOMENDADAS                         [ ] Integrações                 │
   │ [ ] Logo cloud                       [ ] Segurança / compliance      │
   │ [ ] Problema / dor                   [ ] Roadmap                     │
   │ [ ] Solução                          [ ] Time / fundadores           │
   │ [ ] Como funciona                    [ ] Garantia                    │
   │ [ ] Features                         [ ] Antes / depois              │
   │ [ ] Depoimentos                      [ ] Casos de uso                │
   │ [ ] Pricing                          [ ] Currículo (M6/M7)           │
   │ [ ] FAQ                              [ ] Speakers/agenda (M5)        │
   │                                      [ ] Sticky CTA bar              │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M6 ─ Formato pricing (M1/M3/M2/M6/M7) ────────────────────────────┐
   │ A. 1 plano (oferta única) ........ infoproduto, M2 sales page        │
   │ B. 2 planos (free + paid) ........ SaaS freemium                     │
   │ C. 3 planos (good/better/best) ... SaaS B2B clássico                 │
   │ D. 4+ planos ..................... ladder com enterprise             │
   │ E. Custom / "Fale com vendas" .... enterprise puro                   │
   │                                                                      │
   │ Toggle monthly/yearly? ........... [sim] [não]                       │
   │ Comparison table? ................ [sim] [não]                       │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M7 ─ Específico de Event/Webinar (M5) ────────────────────────────┐
   │ Tipo .............. [webinar online] [conferência] [workshop]       │
   │ Free ou pago? ..... [free] [pago R$___] [freemium com upsell]        │
   │ Live ou gravado? .. [live] [evergreen] [híbrido]                     │
   │ Speakers (qtos) ... ___                                              │
   │ Agenda detalhada? . [sim — qtos blocos] [não]                        │
   │ Replay disponível? [sim] [não] [só pra inscritos pagos]              │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.M.R ─ Comportamento responsivo (★ = default, sempre confirmados) ─┐
   │ Hero ............ [stack mobile/side-by-side desktop ★]              │
   │ Bento grid ...... [colapsa 1col mobile ★] [esconde blocos]           │
   │ Logo cloud ...... [marquee mobile ★] [grid 2x4] [esconder]           │
   │ Pricing ......... [tabs mobile ★] [carousel] [stack vertical]        │
   │ Testimonials .... [carousel mobile ★] [stack] [grid mantém]          │
   │ CTA repetido .... [sticky CTA bar mobile ★] [só inline] [floating]   │
   │ FAQ ............. [accordion ambos ★]                                │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 1.A — FAMÍLIA APLICAÇÃO / OPERACIONAL

> Aplica para: A1 Dashboard, A2 SaaS App, A3 Settings, A4 Course-LMS, A5 Community, A6 Membership-area

```
   ┌─ Q.A1 ─ Sub-tipo (se A1 Dashboard) ──────────────────────────────────┐
   │ A. Analytics / BI                F. Marketing / campanhas            │
   │ B. Admin / Backoffice            G. Operacional / Logística          │
   │ C. CRM / Pipeline                H. DevOps / Monitoring              │
   │ D. Support / Helpdesk            I. Outro                            │
   │ E. Financeiro                                                        │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A2 ─ Decisão/ação principal ──────────────────────────────────────┐
   │ "O que essa pessoa precisa decidir/fazer aqui?"                      │
   │ Ex: "decidir aprovar/rejeitar pagamento suspeito"                    │
   │     "completar uma aula e marcar progresso"                          │
   │     "responder uma thread da comunidade"                             │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A3 ─ Métricas/itens principais (top 3) ───────────────────────────┐
   │ Para A1/A2: top 3 KPIs ou entidades                                  │
   │ Para A4: módulos, % progresso, próxima aula                          │
   │ Para A5: threads ativas, notificações, posts próprios                │
   │ Para A6: conteúdos novos, badges, status assinatura                  │
   │   1. ___________                                                     │
   │   2. ___________                                                     │
   │   3. ___________                                                     │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A4 ─ Ações rápidas (até 5) ───────────────────────────────────────┐
   │  • ___________  • ___________  • ___________                         │
   │  • ___________  • ___________                                        │
   │   → 1 ação dominante = primary CTA fixo no header                    │
   │   → 2-3 = split-button no header                                     │
   │   → 4+ = command palette (⌘K)                                        │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A5 ─ Densidade ───────────────────────────────────────────────────┐
   │ [1] Sparse — Stripe/Vercel home                                      │
   │ [2] Medium ★ — Linear inbox, Resend logs                             │
   │ [3] Dense — Notion DB, Airtable, Linear all-issues                   │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A6 ─ Filtros essenciais ──────────────────────────────────────────┐
   │ [ ] Date range  [ ] Status  [ ] Categoria/tag  [ ] Assignee          │
   │ [ ] Busca text  [ ] Range valor  [ ] Localização  [ ] Outro: ___     │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A7 ─ Estados que precisam existir ────────────────────────────────┐
   │ [✓] Loading ★  [✓] Empty ★  [✓] Error ★                              │
   │ [ ] Permission denied (403)                                          │
   │ [ ] No results (filtro vazio)                                        │
   │ [ ] Onboarding in-app (precisa configurar antes)                     │
   │ [ ] Offline                                                          │
   │ [ ] Limite atingido / paywall                                        │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A8 ─ Visualização principal ──────────────────────────────────────┐
   │ A. Tabela     B. Gráfico       C. Cards/grid    D. Lista/Feed        │
   │ E. Kanban     F. Calendar      G. Mapa          H. Mix               │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A9 ─ Tom operacional (refina Q.U3) ───────────────────────────────┐
   │ Linear-like  ► denso, neutro, dark-first                             │
   │ Notion-like  ► espaçoso, claro, ilustrado                            │
   │ SAP-like     ► formal, denso, formulário-pesado                      │
   │ Vercel-like  ► clean, dark capable, elegant ★ default                │
   │ Apple-like   ► simples, premium, mobile-aware                        │
   │ → IMPORTANTE: pool de componentes do dashboard EXCLUI WebGL          │
   │   pesado de LP. Curator usa shadcn + ScrollX data-components         │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A10 ─ Real-time? ─────────────────────────────────────────────────┐
   │ [ ] Sim — [websocket] [polling Xs] [push]                            │
   │ [ ] Não — refresh manual                                             │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A11 ─ Multi-tenant / Permissões ──────────────────────────────────┐
   │ [ ] Single user (pessoal)                                            │
   │ [ ] Workspace/team (multiple users compartilham)                     │
   │ [ ] Multi-tenant SaaS (clientes ≠)                                   │
   │ Roles? ........... [admin/member] [admin/editor/viewer] [custom]     │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A12 ─ Settings/Account específico (A3) ───────────────────────────┐
   │ Seções necessárias:                                                  │
   │ [ ] Profile     [ ] Security (2FA, password)                         │
   │ [ ] Billing     [ ] Team members                                     │
   │ [ ] Notifications  [ ] Integrations                                  │
   │ [ ] API keys    [ ] Audit log                                        │
   │ [ ] Plan/Subscription  [ ] Invoices                                  │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A13 ─ Course/LMS específico (A4) ─────────────────────────────────┐
   │ Estrutura ........ [módulos > aulas] [só aulas] [trilhas]            │
   │ Tipo de aula ..... [vídeo] [texto] [áudio] [misto]                   │
   │ Quiz/avaliação? .. [não] [por aula] [por módulo] [final]             │
   │ Certificado? ..... [não] [final do curso] [por módulo]               │
   │ Comments por aula  [sim] [não]                                       │
   │ Anotações aluno?   [sim] [não]                                       │
   │ Downloads? ....... [sim — recursos] [não]                            │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A14 ─ Community/Forum específico (A5) ────────────────────────────┐
   │ Estilo ........... [Discord-like] [Reddit-like] [Discourse-like]     │
   │                    [Circle-like] [Slack-like]                        │
   │ Reactions? ....... [👍 só] [emoji set] [custom emoji] [não]          │
   │ Voting? .......... [up-down] [só up] [não]                           │
   │ Threading? ....... [flat] [nested 1 nível] [nested completo]         │
   │ Channels/spaces? . [único] [múltiplos] [pagos vs free]               │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.A.R ─ Comportamento responsivo (★ = default) ─────────────────────┐
   │ Sidebar ......... [drawer mobile ★] [bottom nav] [esconder]          │
   │ Tabela .......... [cards mobile ★] [scroll horizontal] [colunas-]    │
   │ Filtros ......... [sheet mobile ★] [drawer] [collapsed chip bar]     │
   │ Charts .......... [simplificar mobile ★] [esconder] [tabs]           │
   │ Command palette . [⌘K desktop / botão flutuante mobile ★]            │
   │ Métricas grid ... [stack 1col mobile ★] [2col tablet] [4col desktop] │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 1.E — FAMÍLIA E-COMMERCE

> Aplica para: E1 Loja, E2 PDP, E3 Cart, E4 Checkout

```
   ┌─ Q.E1 ─ Modelo de e-commerce ────────────────────────────────────────┐
   │ A. D2C single-brand (1 marca, focada)                                │
   │ B. Marketplace (vários sellers)                                      │
   │ C. B2B wholesale (preço por cliente, MOQ)                            │
   │ D. Catálogo digital (sem checkout, lead-gen)                         │
   │ E. Subscription box (recorrente)                                     │
   │ F. Print-on-demand                                                   │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E2 ─ Tipo de produto ─────────────────────────────────────────────┐
   │ [ ] Físico                  [ ] Digital (download)                   │
   │ [ ] Serviço/booking         [ ] Misto                                │
   │ Tem variantes? ..... [não] [cor] [tamanho] [cor+tamanho] [bundle]    │
   │ SKUs aproximados ... [<10] [10-100] [100-1k] [1k+]                   │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E3 ─ Diferencial visual ──────────────────────────────────────────┐
   │ A. Editorial / Luxury ───► tipografia forte, fotos full-bleed,       │
   │                            ScrollX/animated-testimonials,            │
   │                            shadcn carousel + bento                   │
   │ B. Utilitário / Direto ──► shadcn puro, grid denso, foco preço/promo │
   │ C. Fast-fashion / Pop ───► ScrollX gravity, card-flip, cores fortes  │
   │ D. Tech-product ─────────► Animate-UI hero + ForgeUI text-shimmer    │
   │ E. Artesanal / Boutique ─► tipografia serif, paleta natural          │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E4 ─ Específico de Loja/Catálogo (E1) ────────────────────────────┐
   │ Layout home ......... [hero+grid] [grid puro] [carousel-driven]      │
   │ Filtros essenciais .. [ ] Categoria  [ ] Preço  [ ] Cor  [ ] Tamanho │
   │                       [ ] Marca     [ ] Avaliação [ ] Disponível    │
   │                       [ ] Outro: ___                                 │
   │ Busca? .............. [básica] [autocomplete] [busca semântica/AI]   │
   │ Ordenação ........... [relevância] [preço] [novidades] [bestseller]  │
   │ Curadoria ........... [coleções] [editor's pick] [tendências] [não]  │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E5 ─ Específico de PDP / Product page (E2) ───────────────────────┐
   │ Galeria ............. [grid lateral] [slider full] [zoom/lightbox]   │
   │ Variant picker ...... [swatches cor] [size buttons] [dropdown]       │
   │ Estoque visível? .... [sempre] [só baixo estoque] [nunca]            │
   │ Reviews integradas? . [sim — agregada+lista] [só nota] [não]         │
   │ Recomendações ....... [related products] [bought-together] [não]     │
   │ Sticky add-to-cart? . [sim em mobile ★] [sim sempre] [não]           │
   │ Detalhes técnicos ... [tabs] [accordion] [tudo flat]                 │
   │ Frete preview ....... [calculadora CEP] [estimativa] [não]           │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E6 ─ Específico de Cart / Carrinho (E3) ──────────────────────────┐
   │ Layout ............. [drawer lateral] [página dedicada] [popup]      │
   │ Cupom desconto? .... [sim] [não]                                     │
   │ Order bump? ........ [sim — qtos itens] [não]                        │
   │ Cross-sell ......... [sim — qtos slots] [não]                        │
   │ Frete preview? ..... [calculadora CEP] [não]                         │
   │ Estimativa entrega . [sim] [não]                                     │
   │ Save for later? .... [sim] [não]                                     │
   │ Carrinho abandonado [exit-intent popup] [email automático] [não]     │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E7 ─ Específico de Checkout (E4) ─────────────────────────────────┐
   │ Formato ............ [single-page] [multi-step] [accordion]         │
   │ Steps esperados:                                                     │
   │   [ ] Login/Guest    [ ] Endereço      [ ] Frete                     │
   │   [ ] Pagamento      [ ] Revisão       [ ] Confirmação               │
   │ Métodos pagamento . [ ] Cartão  [ ] PIX  [ ] Boleto  [ ] Apple Pay   │
   │                     [ ] Google Pay  [ ] PayPal  [ ] Crypto           │
   │ Provider ........... [Stripe] [Mercado Pago] [Pagar.me] [Asaas]     │
   │                      [Stone] [PagSeguro] [Iugu] [outro]              │
   │ 1-click checkout? .. [sim — Shop Pay/Apple Pay] [não]                │
   │ Order bump? ........ [sim] [não]                                     │
   │ Upsell pós-compra? . [sim] [não]                                     │
   │ Recuperação ........ [exit-intent] [timer] [retry payment] [não]     │
   │ Trust badges ....... [SSL] [selo segurança] [garantia X dias]        │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.E.R ─ Comportamento responsivo (★ = default) ─────────────────────┐
   │ PDP gallery ..... [swipeable mobile ★] [stacked com zoom desktop]    │
   │ Filtros loja .... [drawer mobile ★] [bottom sheet] [chip bar topo]   │
   │ Cart ............ [drawer ambos ★] [página] [bottom sheet mobile]    │
   │ Checkout ........ [single-page mobile ★] [multi-step ambos]          │
   │ Variant picker .. [bottom sheet mobile ★] [inline desktop]           │
   │ Sticky add-cart . [bottom mobile ★] [não desktop]                    │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 1.C — FAMÍLIA CONTEÚDO / INFORMAÇÃO

> Aplica para: C1 Blog, C2 Docs, C3 Portfolio, C4 Institucional

```
   ┌─ Q.C1 ─ Específico de Blog (C1) ─────────────────────────────────────┐
   │ Listagem ........... [grid cards] [lista vertical] [magazine layout] │
   │                      [featured + grid] [por categoria]               │
   │ Tipo conteúdo ...... [artigo] [podcast] [vídeo] [misto]              │
   │ Autores ............ [único] [múltiplos com perfil]                  │
   │ Categorização ...... [tags] [categorias] [ambos] [nenhum]            │
   │ Newsletter signup .. [hero] [sticky] [end-of-post] [popup]           │
   │ Comments ........... [Disqus] [custom] [não]                         │
   │ TOC artigo? ........ [sim — sticky lateral] [sim — top] [não]        │
   │ Reading time? ...... [sim] [não]                                     │
   │ Related posts? ..... [sim — fim do artigo] [sidebar] [não]           │
   │ Pesquisa ........... [básica] [Algolia] [Pagefind/local] [não]       │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.C2 ─ Específico de Docs/Help center (C2) ─────────────────────────┐
   │ Hierarquia ......... [getting-started > guides > API ref]            │
   │                      [só guides] [knowledge base flat]               │
   │ Layout ............. [3-col: sidebar+content+toc] [2-col]            │
   │                      [single-col]                                    │
   │ Pesquisa ........... [Algolia DocSearch] [Pagefind] [básica]         │
   │ Versionamento ...... [v1, v2 etc] [stable/beta] [não]                │
   │ Code examples? ..... [snippets simples] [tabs por linguagem]         │
   │                      [tabs + curl + lib]                             │
   │ API reference ...... [estilo Stripe] [estilo OpenAPI/Redoc] [não]    │
   │ Feedback widget? ... [😀😐☹️ "isso ajudou?"] [não]                   │
   │ Edit on GitHub? .... [sim] [não]                                     │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.C3 ─ Específico de Portfolio (C3) ────────────────────────────────┐
   │ Tipo ............... [agência] [pessoal/freelancer] [fotografia]     │
   │                      [estúdio criativo] [arquiteto/designer]         │
   │ Cases/projetos ..... qtos? ___                                       │
   │ Visualização ....... [grid uniforme] [masonry] [full-bleed scroll]   │
   │                      [horizontal scroll] [bento grid]                │
   │ Detalhe do case .... [galeria + texto] [storytelling longo]          │
   │                      [só visual, zero texto]                         │
   │ Process/método ..... [seção dedicada] [diluído nos cases] [não]      │
   │ Time/about ......... [destacado] [secundário]                        │
   │ CTA principal ...... [contato] [agendar call] [orçamento]            │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.C4 ─ Específico de Institucional (C4) ────────────────────────────┐
   │ Páginas necessárias                                                  │
   │ [ ] About (história, missão)                                         │
   │ [ ] Team (qtas pessoas? ___)                                         │
   │ [ ] Careers (vagas abertas? ___)                                     │
   │ [ ] Contact (form + endereço + map)                                  │
   │ [ ] Press (kit imprensa, releases)                                   │
   │ [ ] Investors                                                        │
   │ [ ] Legal (privacy, terms, LGPD)                                     │
   │ Tom ................ [corporate sério] [startup moderna]             │
   │                      [agência criativa] [editorial premium]          │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.C.R ─ Comportamento responsivo (★ = default) ─────────────────────┐
   │ Sidebar docs .... [drawer mobile ★] [hamburger]                      │
   │ TOC ............. [bottom sheet mobile] [esconder] [sticky right]    │
   │ Listagem blog ... [1col mobile ★] [2col tablet] [3col desktop]       │
   │ Portfolio grid .. [1col mobile ★] [2col tablet] [3-4col desktop]     │
   │ Form contato .... [stack ambos ★]                                    │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 1.F — FAMÍLIA FLUXOS (Auth + Onboarding)

> Aplica para: F1 Auth, F2 Onboarding

```
   ┌─ Q.F1 ─ Específico de Auth (F1) ─────────────────────────────────────┐
   │ Métodos ............ [ ] email+senha  [ ] magic link                 │
   │                      [ ] Google      [ ] GitHub                      │
   │                      [ ] Apple       [ ] Microsoft                   │
   │                      [ ] Facebook    [ ] SSO (SAML/OIDC)             │
   │                      [ ] Phone OTP   [ ] Passkey/WebAuthn            │
   │ Signup fields ...... [só email] [email+senha] [+nome] [+empresa]    │
   │                      [progressive — coleta depois]                  │
   │ 2FA ................ [não] [opcional TOTP] [obrigatório]             │
   │ Email verification . [obrigatório] [opcional] [não]                  │
   │ Recuperação ........ [magic link] [reset por email] [perguntas]      │
   │ Layout ............. [split — visual+form] [centered card]           │
   │                      [full-bleed visual + sidebar form]              │
   │ Provider ........... [Clerk] [Supabase] [Auth0] [NextAuth]           │
   │                      [Firebase] [WorkOS] [custom]                    │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.F2 ─ Específico de Onboarding (F2) ───────────────────────────────┐
   │ Tipo ............... [welcome screen + form de setup]                │
   │                      [tour interativo do produto]                    │
   │                      [checklist gamificado]                          │
   │                      [video + setup]                                 │
   │                      [empty-state-driven (preenche conforme usa)]    │
   │ Steps ............. [1-2 — minimalista] [3-5 — clássico]             │
   │                      [6+ — detalhado, salva progresso]               │
   │ Coleta personalização? [sim — perguntas] [importa de redes] [não]    │
   │ Sample data? ....... [cria dados demo] [tutorial guiado] [vazio]     │
   │ Pode pular? ........ [sim — skip visível] [parcial] [não]            │
   │ Conexões/integração [Google] [Slack] [GitHub] [outro] [nenhuma]      │
   │ Convite team ....... [sim] [não]                                     │
   │ Confirmação final .. [success screen + CTA] [redireciona pra app]    │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ Q.F.R ─ Comportamento responsivo (★ = default) ─────────────────────┐
   │ Auth split ...... [stacked mobile ★] [side-by-side desktop]          │
   │ Onboarding ...... [progress visível ambos ★] [steps adapta]          │
   │ Form ............ [stack ambos ★]                                    │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 2 — RESTRIÇÕES TÉCNICAS (universal, sempre)

```
   ┌─ STACK ──────────────────────────────────────────────────────────────┐
   │ Framework ........... [Next.js App Router ★] [Vite+React] [Astro]    │
   │                       [SvelteKit] [Nuxt] [outro]                     │
   │ Tailwind ............ [v4 ★] [v3]                                    │
   │ shadcn/ui ........... [já instalado] [instalar agora ★]              │
   │ Package manager ..... [pnpm ★] [npm] [bun] [yarn]                    │
   │ TypeScript .......... [sim ★] [não]                                  │
   │ ORM (se aplicável) .. [Drizzle] [Prisma] [Kysely] [n/a]              │
   │ Hospedagem .......... [Vercel ★] [outro]                             │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ PRIORIDADES ────────────────────────────────────────────────────────┐
   │ Mobile-first ........ HARD RULE: SEMPRE crítico (não-negociável)     │
   │ Performance ......... LCP alvo: ___s    (default: <2.5s)             │
   │ SEO ................. [crítico — público] [normal] [logado-ignorar]  │
   │ Acessibilidade ...... [WCAG AA ★] [AAA] [básico]                     │
   │ i18n ................ [PT só] [PT+EN] [multi via next-intl]          │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ BRAND ──────────────────────────────────────────────────────────────┐
   │ Cor primária ........ HEX ou "decida você"                           │
   │ Cor secundária ...... HEX ou "decida você"                           │
   │ Fonte heading ....... ou "decida você"                               │
   │ Fonte body .......... ou "decida você"                               │
   │ Logo ................ [tenho — cole URL] [não tenho] [decidir depois]│
   │ Referências visuais . URLs (Linear, Stripe, etc) ou "estilo de X"    │
   └──────────────────────────────────────────────────────────────────────┘

   ┌─ INTEGRAÇÕES (se aplicável) ─────────────────────────────────────────┐
   │ Auth provider ....... [Clerk] [Supabase] [Auth0] [NextAuth] [n/a]    │
   │ DB provider ......... [Supabase] [Neon] [Planetscale] [n/a]          │
   │ Pagamentos .......... [Stripe] [Mercado Pago] [Pagar.me] [n/a]       │
   │ Email ............... [Resend] [SendGrid] [Postmark] [n/a]           │
   │ Analytics ........... [PostHog] [Vercel Analytics] [GA4] [n/a]       │
   │ CMS (conteúdo) ...... [Sanity] [Payload] [Contentful] [MDX] [n/a]    │
   │ Video ............... [Mux] [Vimeo] [YouTube embed] [n/a]            │
   │ Search .............. [Algolia] [Pagefind] [Meilisearch] [n/a]       │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## FASE 3 — CONFIRMAÇÃO

```
═══════════════════════════════════════════════════════════════════════════
  RESUMO DO BRIEF                                       [família/sub-tipo]
═══════════════════════════════════════════════════════════════════════════
  Tipo .................. {tipo classificado em F0 + sub-tipo}
  Nicho ................. {Q.U1}
  Público ............... {Q.U2}
  Tom visual ............ {Q.U3 + override de família se aplicável}
  Animação .............. {Q.U4}
  Idioma + cor mode ..... {Q.U5}
  Viewports ............. {Q.U6 — sempre inclui mobile/tablet/desktop ★}
  Sub-questões família .. {Q.M*/A*/E*/C*/F* relevantes}
  Comportamento mobile .. {Q.X.R — defaults aplicados}

═══════════════════════════════════════════════════════════════════════════
  ESTRUTURA / SEÇÕES / ESTADOS                       [família-específico]
═══════════════════════════════════════════════════════════════════════════
  {seções da página OU rotas do app OU estados das telas}

═══════════════════════════════════════════════════════════════════════════
  POOL DE COMPONENTES PROVÁVEIS                       [curator vai validar]
═══════════════════════════════════════════════════════════════════════════
  {tabela: seção/tela → componente provável → registry → razão}

═══════════════════════════════════════════════════════════════════════════
  STACK + INTEGRAÇÕES
═══════════════════════════════════════════════════════════════════════════
  {Fase 2 resumida}

═══════════════════════════════════════════════════════════════════════════
  Confirma? [s / n / ajustar X / refazer Q.Y]
═══════════════════════════════════════════════════════════════════════════
```

---

## FAST TRACK (poweruser)

```
   Mande tudo de uma vez:
   "E4 (checkout) / single-brand cosmético / D2C / 3 steps /
    Stripe + PIX / cupom + order bump / mobile crítico / dark+light /
    Next.js + Tailwind v4"

   Agente parseia → pula direto pra Fase 3 (confirmação).
   Só pergunta especificamente o que ficou ambíguo.
```

---

## REGRAS COMPORTAMENTAIS DO AGENTE

1. **Nunca assumir defaults silenciosamente.** Mostrar todos os defaults na Fase 3 e pedir confirmação explícita.

2. **Mobile/desktop é critério de aceite.** Em qualquer ambiguidade sobre comportamento responsivo, perguntar.

3. **Toda resposta drive um corte de pool.** Após o intake, o agente deve apresentar o pool de componentes provável (Fase 3) — não escolher silenciosamente.

4. **Usuário pode dizer "padrão".** Se disser, agente preenche Q.M5/Q.A6/etc com o blueprint do sub-tipo e mostra o que assumiu na Fase 3.

5. **Em conflito entre tom (Q.U3) e família, família ganha.** Ex: tom "Tech/Futurista" + família A1 (Dashboard) → curator ainda exclui WebGL pesado, porque é dashboard.

6. **Sempre listar viewports na confirmação final.** Mesmo que o usuário não tenha mencionado.
