---
name: design-os-build-content
description: Use após o intake quando o tipo for família C (Conteúdo/Informação) — Blog/Magazine, Documentation/Help center, Portfolio/Showcase, Página Institucional. Foco em legibilidade, hierarquia tipográfica, navegação clara, e SEO. Mobile reading experience é prioridade.
---

# Build Content — Blog, Docs, Portfolio, Institucional

Conteúdo é sobre legibilidade. Hierarquia tipográfica > efeitos. Mobile reading > desktop bonito. SEO > visual "uau".

**Princípio:** o usuário veio ler/encontrar algo. Tudo na tela deve ajudar isso.

---

## Blueprint por sub-tipo

### C1 — Blog / Magazine

```
Header
  ├── Logo + nav primária (categorias) + search + dark toggle
  └── Newsletter inline (sutil)

Listagem
  ├── Featured post (1 grande)
  ├── Grid de posts (cards: imagem + categoria + título + preview + autor + data)
  └── Sidebar opcional (categorias, populares, newsletter)

Artigo
  ├── Breadcrumb
  ├── Header: categoria + título + autor + data + reading time
  ├── Hero image (full-bleed ou contained)
  ├── TOC (sticky lateral ou collapsable mobile)
  ├── Conteúdo (prose tipográfico)
  ├── Author card no fim
  ├── Related posts (3-4)
  ├── Newsletter signup
  └── Comments (opcional)

Footer
```

### C2 — Documentation / Help center

```
Header (logo + search + version + GitHub)
Layout 3-col
  ├── Sidebar esquerda (navegação hierárquica)
  ├── Content (prose + code examples)
  └── Sidebar direita (TOC da página + edit-on-github + feedback)

Search palette ⌘K (Algolia DocSearch ou Pagefind)

Code blocks:
  ├── Syntax highlighting (Shiki)
  ├── Copy button
  ├── Tabs por linguagem (curl / JS / Python / etc)
  └── Inline code com background sutil

Componentes inline:
  ├── Callouts (info, warning, danger, tip)
  ├── Tabs
  ├── Accordions
  └── API reference style cards (param, type, default, description)
```

### C3 — Portfolio / Showcase

```
Hero (intro pessoal/agência + visual statement)
Cases destacados (grid ou full-bleed scroll)
  └── Cada case: imagem + cliente + serviço + ano + link
About / processo (resumido)
Testimonials de clientes
Contact / CTA
Footer
```

Detalhe do case:
```
Header (cliente + ano + serviço)
Hero do case (imagem grande)
Briefing / desafio
Solução / processo
Galeria de resultado (mosaico, full-bleed)
Métricas / impacto
Próximo case (transição)
```

### C4 — Página Institucional

```
About:
  ├── Hero (missão/visão)
  ├── História / timeline
  ├── Time (foto + nome + cargo)
  └── CTA

Team:
  ├── Hero (cultura)
  ├── Grid de membros (foto + bio curta + LinkedIn)
  └── CTA careers

Careers:
  ├── Hero (porque trabalhar aqui)
  ├── Benefícios
  ├── Vagas abertas (cards)
  └── CTA aplicação

Contact:
  ├── Form contato (nome + email + msg)
  ├── Endereço + map
  ├── Email/telefone diretos
  └── Redes sociais
```

---

## Padrões responsivos

### Listagem blog
- Mobile: 1col cards stacked
- Tablet: 2col
- Desktop: 3col + sidebar opcional

### Artigo
- Mobile: full-width content, max-width readability (~65 chars/linha), TOC em bottom sheet
- Tablet: content centralizado max-w-2xl
- Desktop: 3-col com sidebar TOC sticky

### Docs
- Mobile: sidebar em drawer, content full
- Tablet: sidebar collapsed, content + TOC drawer
- Desktop: 3-col com sidebars fixos

### Portfolio grid
- Mobile: 1col com cases full-bleed
- Tablet: 2col
- Desktop: 3col, masonry, OU full-bleed scroll horizontal

### About / institucional
- Mobile: sections empilhadas, fotos contidas
- Desktop: layouts editoriais (assimétricos OK)

---

## Tipografia (parâmetros recomendados)

```
Body            16-18px (mobile), 17-19px (desktop)
Line-height     1.6-1.75
Max width       ~65-75 chars (~600-720px)
H1              text-3xl to text-5xl (mobile-desktop)
H2              text-2xl to text-3xl
H3              text-xl to text-2xl
H4-H6           proporcionais
Code inline     mono + background-muted, padding 2px 6px
Code block      Shiki, syntax highlighting, max-h with scroll, copy button
Blockquote      border-left + italic + muted color
Links           underline ou color + underline-offset
```

Fonts típicas:
- Sans (UI): Inter, Geist, SF Pro
- Serif (long-form reading): Source Serif, Charter, Newsreader
- Mono (code): JetBrains Mono, Fira Code, Geist Mono

---

## Componentes recomendados

| Seção | Pool primário | Alternativa |
|---|---|---|
| Header docs | shadcn nav + comando ⌘K | - |
| Sidebar docs | shadcn sidebar | custom |
| Article prose | `@tailwindcss/typography` (`prose-` classes) | custom |
| TOC | scroll-spy custom | `@scrollx/scroll-progress` |
| Code blocks | Shiki via `rehype-pretty-code` | `react-syntax-highlighter` |
| Callouts | shadcn alert variants | custom |
| Tabs (linguagens) | `shadcn/tabs` | `@scrollx/animated-tabs` |
| Search docs | Algolia DocSearch ou Pagefind | - |
| Card post | shadcn card + image | - |
| Author card | shadcn card + avatar | - |
| Form contato | `shadcn/form` + react-hook-form + zod | - |
| Map | Google Maps embed ou Mapbox | - |
| Portfolio grid | grid Tailwind ou masonry | - |
| Image gallery | `embla-carousel` | lightbox custom |
| Newsletter form | shadcn input + button | provider widget (ConvertKit etc) |

---

## Erros típicos a evitar

```
✗ Body font < 16px em mobile (cansa)
✗ Line-height baixo (<1.5) em prose
✗ Linhas com 100+ chars (perde foco)
✗ Hero artigo com gradient pesado (atrapalha leitura abaixo)
✗ TOC que não scroll-spy
✗ Code block sem copy button
✗ Search ruim em docs (palavras parciais não funcionam)
✗ Versionamento confuso (v1 vs v2 não claro)
✗ Portfolio sem context (só imagem, zero texto)
✗ Institucional com hero animado distrai (foco é informação)
✗ Form contato sem feedback de submit
✗ Map iframe pesado sem lazy load
✗ Mobile: TOC ocupando metade da tela
✗ Dark mode com prose contrast baixo
```

---

## SEO essencials

```
✓ Title tag único + descritivo (50-60 chars)
✓ Meta description (150-160 chars)
✓ OG image (1200x630, com texto legível)
✓ Twitter card
✓ Schema.org (Article, BreadcrumbList, Organization, FAQPage)
✓ Canonical URL
✓ Sitemap.xml
✓ Robots.txt
✓ Heading hierarchy correta (1 h1 por página)
✓ Alt em todas as imagens
✓ Internal linking entre posts/docs relacionados
✓ URL slug humano (não /post?id=123)
```

---

## QA específico de conteúdo

Antes do code-reviewer:

- [ ] Tipografia legível em mobile (16-18px body, 1.6+ line-height)
- [ ] Max-width controlado em prose (~65ch)
- [ ] Heading hierarchy (h1 único, sem pulos)
- [ ] TOC funciona com scroll-spy
- [ ] Code blocks com copy button
- [ ] Search funciona (se prometido)
- [ ] Imagens com alt
- [ ] Reading time / data de publicação onde aplicável
- [ ] Internal links entre conteúdos relacionados
- [ ] Newsletter form com feedback de submit
- [ ] OG image presente
- [ ] Schema.org básico
- [ ] Mobile reading: testou abrir em iPhone SE-like (375px)?
- [ ] Dark mode preservou contraste em prose
- [ ] Portfolio: contexto + processo, não só imagem
