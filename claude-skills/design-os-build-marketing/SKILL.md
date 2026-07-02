---
name: design-os-build-marketing
description: Use após o intake quando o tipo for família M (Marketing/Conversão) — Landing Page, Sales Page/VSL, Pricing standalone, Waitlist, Event/Webinar, Course-sales, Membership-sales. Contém blueprints de estrutura por sub-tipo, padrões mobile/desktop, erros a evitar, componentes mapeados.
---

# Build Marketing — Landing Pages, Sales, Waitlist, Event, Course/Membership Sales

Marketing não é coleção de seções bonitas. É sequência de argumentos visuais e textuais que conduzem o usuário até o CTA.

**Princípio:** estrutura ANTES de visual. Visual ANTES de animação. Animação só onde reforça o argumento.

> **Mercado BR (idioma=PT):** consulte `docs/ai-design/br-defaults.md` antes de implementar — define WhatsApp helper, máscaras (telefone/CEP/CPF/CNPJ), trust signals BR, LGPD, formatação pt-BR. Aplica defaults sem perguntar quando intake confirma BR.

---

## Blueprint por sub-tipo

### M1 — Landing Page padrão (SaaS, App, Serviço)

```
Navbar (slim, CTA primário visível)
Hero (promessa + sub + CTA + visual)
Logo cloud / prova rápida
Problema (dor amplificada)
Solução (transição: "e se houvesse...")
Como funciona (3-4 passos)
Features (3-6 cards)
Depoimentos (3-5 + foto)
Pricing (1-3 planos)
FAQ (5-8 perguntas)
CTA final (reforço da promessa + botão)
Footer
```

### M2 — Sales Page / VSL (infoproduto, alto ticket)

```
Header minimal (sem distrações)
Hero promessa + VSL (vídeo principal)
Prova rápida (resultados, depoimentos curtos)
Problema (dor + agitação)
Quem sou eu (autoridade do criador)
Solução / método
O que você recebe (módulos/conteúdo destrinchado)
Resultados de alunos (longo, prova social)
Stack de oferta (oferta + bônus + valor agregado)
Pricing (com pricing breakdown e desconto destacado)
Garantia
Urgência/escassez (vagas/tempo)
FAQ (objeções)
CTA final (botão grande + reforço)
PS (lembrete final)
```

### M3 — Pricing standalone

```
Header + breadcrumb
Toggle monthly/yearly
Cards de planos (1-4)
Comparison table detalhada
FAQ específica de pricing
CTA agendar / contato vendas
```

### M4 — Waitlist / Pre-launch

```
Hero ultra-minimalista (visão + form)
Email form proeminente
Visão do produto (3-4 mockups ou cards)
Por que entrar agora (escassez + early access perks)
Prova de quem está construindo
Footer
```

### M5 — Event / Webinar

```
Hero (data + tema + form de inscrição)
Quem deveria assistir
Agenda (horário a horário)
Speakers (foto + bio + LinkedIn)
Sobre o organizador
FAQ
CTA final
Footer
```

### M6 — Course sales

```
Hero (transformação prometida + CTA)
Quem é pra você / pra quem não é
Problema atual (estado antes)
Solução (método/curso)
O que você vai aprender (módulos)
Currículo detalhado (acordeão por módulo)
Bônus
Quem é o instrutor (autoridade)
Resultados de alunos (transformações)
Stack de oferta + pricing
Garantia
FAQ
CTA final + urgência
```

### M7 — Membership sales

```
Hero (valor recorrente + CTA)
O que membros têm acesso
Comunidade ativa (mostrar números)
Conteúdo novo toda semana/mês
Pricing recorrente (mensal/anual com desconto)
Como cancelar (transparência aumenta conversão)
FAQ
CTA final
```

---

## Padrões responsivos (mobile-first obrigatório)

### Hero
- Mobile (320-640): stack vertical, h1 max `text-4xl`, CTA full-width, visual em baixo
- Tablet (640-1024): stack ou side-by-side, h1 `text-5xl`
- Desktop (≥1024): side-by-side com visual à direita, h1 `text-6xl`+
- CTA primário sempre visível acima da dobra em todos os viewports

### Logo cloud
- Mobile: marquee horizontal contínuo (max 6 logos visíveis)
- Tablet+: grid 2x4 ou marquee mais lento
- Sem hover effects em touch (mobile/tablet)

### Bento grid de features
- Mobile: 1 coluna (ou hide alguns blocos secundários)
- Tablet: 2 colunas (ou 2x2 quebrando bento)
- Desktop: bento completo (2x3 ou 3x3 com tamanhos variados)

### Pricing
- Mobile: tabs por plano OU stack vertical com plano destacado expandido
- Tablet: 2 colunas ou stack
- Desktop: 2-3 colunas lado a lado, plano popular destacado

### Depoimentos
- Mobile: carousel single (snap)
- Tablet: 2 colunas grid OU carousel duplo
- Desktop: grid 3 colunas

### CTA final + sticky
- Mobile: botão CTA fixo no bottom (não cobre conteúdo, dá espaço com `padding-bottom`)
- Desktop: CTA inline + repetido em sections

---

## Componentes recomendados por seção

| Seção | Pool primário | Alternativa simples |
|---|---|---|
| Hero clean | `@animate/hero-*` | `shadcn` + gradient |
| Hero futurista | `@forgeui/cloudscape` ou `@scrollx/beams-upstream` | - |
| Logo cloud | `@scrollx/flowing-logos` | CSS marquee custom |
| Bento grid | `@scrollx/bento-grid` | grid Tailwind manual |
| Stats card | `@forgeui/stats-card` | shadcn card + counter |
| Testimonials | `@scrollx/animated-testimonials` ou `@scrollx/kinetic-testimonials` | shadcn carousel |
| FAQ | `shadcn/accordion` | - |
| Pricing card | `@vengeance/pricing` ou shadcn custom | - |
| CTA button principal | `@vengeance/animated-button` ou shadcn variant | - |
| Final CTA section | composto: bg + heading + button | - |
| Footer | shadcn custom | - |
| Text shimmer (premium) | `@forgeui/text-shimmer` | - |
| Border effects (premium) | `@scrollx/border-glide` | - |

> **Sempre delegar ao component-curator a decisão final.**

---

## Erros típicos a evitar

```
✗ Hero bonito com promessa fraca
✗ CTA invisível ou abaixo da dobra em mobile
✗ Excesso de animação acima da dobra (3+ efeitos competindo)
✗ Logo cloud com 12 logos (cansa, perde impacto) — limite 8
✗ Cards de features sem copy útil (só ícone + 1 palavra)
✗ Pricing escondido em "fale conosco" quando o produto é self-serve
✗ FAQ genérico sem responder objeções reais
✗ Mobile com h1 cortado (whitespace-nowrap em text-7xl é bug)
✗ Sticky CTA cobrindo conteúdo principal
✗ Trust badges falsos / depoimentos com stock photo
✗ Mistura de estilos visuais (glass + brutal + neon na mesma página)
```

---

## QA específico de marketing

Antes de chamar code-reviewer, verifique:

- [ ] Promessa entendível em 5 segundos (teste: leia hero em voz alta)
- [ ] CTA primário visível acima da dobra nos 3 viewports
- [ ] CTA repetido pelo menos 3x ao longo da página
- [ ] Sequência narrativa coerente (problema → solução → prova → ação)
- [ ] Prova social genuína, não placeholder
- [ ] Mobile testado mentalmente: 360px sem scroll horizontal
- [ ] Tempo de leitura razoável (LP B2B: 2-3min; sales page: 8-15min OK)
- [ ] Footer tem links legais (privacy, terms)
- [ ] Schema.org básico (organização + produto/oferta)
- [ ] Performance: hero LCP <2.5s mesmo com WebGL (preload, suspense)
