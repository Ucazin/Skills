---
name: design-os-build-app
description: Use após o intake quando o tipo for família A (Aplicação/Operacional) — Dashboard (analytics, admin, CRM, support, financeiro, marketing, ops, devops), SaaS App, Settings/Account, Course/LMS aluno, Community/Forum, Membership area. Contém blueprints de estrutura por sub-tipo, padrões mobile/desktop, estados obrigatórios, componentes mapeados. EVITA WebGL pesado de marketing — usa pool diferente.
---

# Build App — Dashboards, SaaS Apps, Settings, LMS, Community, Membership

Aplicação não é landing page. Não tem promessa, não tem CTA único, não tem "uau". Tem clareza, densidade útil, dados, ações e estados.

**Princípio:** o usuário precisa decidir/agir. Tudo na tela serve esse objetivo. Decoração é ruído.

---

## Blueprint por sub-tipo

### A1 — Dashboard

```
App shell
├── Sidebar (navigation, workspaces)
├── Topbar (breadcrumb, search, user menu, ações globais)
└── Main
    ├── Header de seção (título + ações primárias + filtros gerais)
    ├── Cards de métricas / KPIs (3-4 grandes ou 6-8 médios)
    ├── Visualização principal (tabela / gráfico / lista / kanban)
    ├── Visualizações secundárias (tabela compacta, atividade recente)
    └── Detail panel / drawer (seleção de item)

Estados: loading, empty, error, no-results, permission-denied
```

### A2 — SaaS App (área do produto)

```
App shell
├── Sidebar (entidades primárias: projects, items, etc)
├── Topbar (workspace, search ⌘K, notifications, user)
└── Main
    ├── Lista da entidade (filtros + ações + items)
    ├── Detail view (item selecionado)
    └── Composer / form (criar/editar)
```

### A3 — Settings / Account

```
Layout: sidebar de seções + content area

Seções típicas:
├── Profile (nome, foto, bio)
├── Security (senha, 2FA, sessions)
├── Notifications (preferences)
├── Billing (plan, payment, invoices)
├── Team (members, invites, roles)
├── Integrations (connected apps, API keys)
└── Audit log
```

### A4 — Course/LMS (área do aluno)

```
App shell + sidebar de progresso
├── Continue de onde parou (CTA destacado)
├── Curso atual (módulos com % progresso)
├── Aula em player (vídeo + sidebar de aulas)
├── Recursos (anotações, downloads, quiz)
└── Próximos cursos / certificados
```

### A5 — Community / Forum

```
Layout 3-col (sidebar + feed + sidebar contextual)
├── Sidebar esquerda: canais/spaces/categorias
├── Feed central: threads (lista ou cards)
├── Thread aberta: post + comments + composer
└── Sidebar direita: membros online, regras, eventos
```

### A6 — Membership area (logado)

```
Dashboard pessoal
├── Status assinatura (visível, calmo)
├── Conteúdo novo desde última visita
├── Trilha/progresso
├── Comunidade (link)
├── Recursos exclusivos
└── Suporte / FAQ
```

---

## Estados obrigatórios (regra dura)

Toda área de aplicação DEVE ter:

```
[✓] Loading      → skeleton component (shadcn skeleton)
[✓] Empty        → ilustração + msg clara + CTA inicial
[✓] Error        → msg humana + retry button
```

E quando aplicável:
```
[ ] No-results (filtro retornou vazio — diferente de empty)
[ ] Permission-denied (403 — apresenta opções)
[ ] Onboarding (primeira vez na área, configurar antes)
[ ] Offline (conexão perdida)
[ ] Limit reached (paywall, quota)
```

---

## Padrões responsivos

### Sidebar
- Mobile: drawer (hamburger ou bottom nav 4-5 itens)
- Tablet: collapsed icon-only OU drawer ainda
- Desktop: full width 240-280px expansível

### Tabela
- Mobile: cards stack (uma row = 1 card com chave-valor)
- Tablet: scroll horizontal (com fade indicador) OU tabela com colunas reduzidas
- Desktop: tabela full

### Filtros
- Mobile: bottom sheet OU drawer lateral
- Tablet: drawer lateral
- Desktop: sidebar fixo OU chip bar topo

### Métricas (KPI cards)
- Mobile: stack 1col
- Tablet: 2col
- Desktop: 4col (ou 3col se cards forem grandes)

### Charts
- Mobile: simplificar (line chart > bar chart > donut)
- Tablet+: variantes mais ricas
- Sempre com tooltip touch-friendly

### Command palette ⌘K
- Mobile: botão flutuante grande (FAB) OU bottom sheet
- Desktop: ⌘K shortcut + modal centralizado

---

## Componentes recomendados (POOL DIFERENTE de marketing)

| Seção | Pool primário | Notas |
|---|---|---|
| App shell / Sidebar | `shadcn/sidebar` (v0+) | Padrão |
| Topbar | shadcn custom | Slim, foco em search + user |
| KPI cards | `@scrollx/stats-card` ou `@forgeui/stats-card` (light) | Sem WebGL |
| Tabela | `shadcn/data-table` | Sorting, filtering, pagination |
| Charts | `shadcn/chart` (Recharts wrapped) | Tema integrado |
| Filtros | shadcn select + popover | - |
| Date range | `shadcn/calendar` em popover | - |
| Drawer | `shadcn/drawer` | Touch-friendly mobile |
| Sheet | `shadcn/sheet` | Filtros mobile |
| Command palette | `shadcn/command` | ⌘K |
| Tabs | `shadcn/tabs` | Navegação seções |
| Forms | `shadcn/form` + `react-hook-form` + `zod` | Padrão |
| Dialogs | `shadcn/dialog` | Confirmações |
| Toasts | `shadcn/sonner` | Feedback ação |
| Empty state | shadcn custom + lucide icon | - |
| Skeleton | `shadcn/skeleton` | Loading |
| Avatar | `shadcn/avatar` ou `@scrollx/avatar-group` | - |

**❌ EVITAR em apps:**
- WebGL backgrounds (cloudscape, cosmicrift, etc)
- Hero animados de marketing
- Logo clouds, marquees decorativos
- Border glide, electric-text, etc

> Apps são operacionais. Visual é discreto, dados gritam.

---

## Erros típicos a evitar

```
✗ Dashboard que parece landing page (WebGL, hero gigante, CTA "comece grátis")
✗ Métricas decorativas sem decisão associada
✗ Gráfico sem responder uma pergunta clara
✗ Tabela com 12+ colunas em desktop e ilegível em mobile
✗ Filtros escondidos demais (3 cliques pra filtrar)
✗ Falta de empty/loading/error
✗ Animação em transições de dados (cansa em uso intenso)
✗ Sidebar sem hierarquia (10 itens flat)
✗ Settings tudo numa tela única gigante
✗ Mobile com tabela quebrada (overflow horizontal sem indicação)
✗ Real-time sem indicador "live"
✗ Form sem feedback de erro inline
```

---

## QA específico de aplicação

Antes do code-reviewer:

- [ ] Métrica/decisão principal visível imediatamente acima da dobra
- [ ] Não parece landing page (zero hero promocional, zero WebGL pesado)
- [ ] Filtros acessíveis (1-2 cliques)
- [ ] Estados loading/empty/error existem em toda área de dados
- [ ] Tabela tem versão mobile coerente (cards ou scroll)
- [ ] Command palette ⌘K funciona (se A2 SaaS app)
- [ ] Multi-tenant respeitado (workspace switcher)
- [ ] Permissions check em ações (button disabled vs hidden conforme regra)
- [ ] Audit/log se aplicável (mudanças importantes logadas)
- [ ] Real-time indicators se aplicável (status pulse, last-updated)
- [ ] Touch targets ≥ 44px em mobile
- [ ] Densidade adequada ao escolhido em Q.A5 (sparse/medium/dense)
