---
name: design-os-build-ecommerce
description: Use após o intake quando o tipo for família E (E-commerce) — Loja/Catálogo, Product Page (PDP), Cart/Carrinho, Checkout. Contém blueprints, padrões mobile/desktop específicos para conversão de venda, integração com providers de pagamento (Stripe, MP, Pagar.me, PIX), trust signals, e componentes mapeados.
---

# Build E-commerce — Loja, PDP, Cart, Checkout

E-commerce vive ou morre por conversão. Cada fricção custa dinheiro. Cada surpresa (frete, taxa, lentidão) abandona carrinho.

**Princípio:** velocidade percebida + transparência + trust. Mobile é majoritário no Brasil.

> **Mercado BR (idioma=PT):** consulte `docs/ai-design/br-defaults.md` para padrões de pagamento (PIX obrigatório, providers BR), CEP via ViaCEP, máscaras de input, trust signals brasileiros e LGPD. Aplica defaults quando intake confirma operação BR.

---

## Blueprint por sub-tipo

### E1 — Loja / Catálogo (home + listing)

```
Header (logo + search + cart + user)
Hero / banner promocional (rotativo OU estático)
Coleções / categorias destacadas
Grid de produtos (com filtros laterais)
  ├── Filtros: categoria, preço, marca, cor, tamanho
  ├── Ordenação: relevância, preço, novidade, bestseller
  └── Cards: imagem + nome + preço + add to cart rápido
Featured collection / curadoria
Newsletter signup
Footer (institucional + links)
```

### E2 — Product Page (PDP)

```
Breadcrumb
Galeria + Info principal
  ├── Esquerda: galeria (zoom, multiplas imagens, vídeo)
  └── Direita: nome + preço + variants + stock + CTA
Detalhes técnicos (tabs ou accordion)
Reviews integradas (rating + lista)
Recomendações (related, bought-together)
Sticky add-to-cart em mobile
Trust badges (frete, garantia, pagamento)
```

### E3 — Cart (carrinho)

```
Drawer ou página dedicada

Items list
  ├── Imagem + nome + variant + quantidade + preço
  ├── Remover / mudar quantidade / save for later
Subtotal
Cupom desconto (input + apply)
Frete preview (CEP calculator)
Order bump (1-2 sugestões discretas)
Resumo: subtotal + frete + descontos + total
CTA: "Finalizar compra" (proeminente)
Trust: SSL, formas de pagamento, devolução
```

### E4 — Checkout

```
Single-page (mobile preferível) OU multi-step

Step 1: Identificação
  ├── Login / Guest checkout
  └── Express: Apple Pay / Google Pay / Shop Pay (1-click)

Step 2: Endereço (CEP + autocomplete via API)

Step 3: Frete (opções com prazo + valor)

Step 4: Pagamento
  ├── Métodos: Cartão / PIX / Boleto / Apple Pay / Google Pay
  └── Provider: Stripe / Mercado Pago / Pagar.me / Asaas (BR)

Step 5: Revisão (resumo final)

Step 6: Confirmação (success page + tracking + cross-sell)

Sidebar: order summary fixo (visível durante todos os steps)

Trust signals: SSL badge, segurança PCI, garantia
```

---

## Padrões responsivos (mobile-first crítico — 70% dos acessos)

### Loja home
- Mobile: hero 1 banner, grid 2col produtos, filtros em drawer
- Tablet: grid 3col, filtros em sidebar collapsed
- Desktop: grid 4-5col, filtros em sidebar fixo

### PDP
- Mobile: galeria swipeable (snap), variant em bottom sheet, sticky add-to-cart bottom
- Tablet: galeria + info side-by-side em portrait
- Desktop: 60/40 split (galeria/info)

### Cart
- Mobile: drawer sliding from right OU full-screen
- Desktop: drawer persistente OU página com sidebar de resumo

### Checkout
- Mobile: single-page com accordion de steps
- Desktop: multi-step com sidebar de resumo fixo

---

## Métodos de pagamento Brasil

```
PIX           → essencial em BR. Chave + QR code + copia/cola
Cartão        → split em até 12x sem juros é forte signal
Boleto        → ainda usado, mas converte menos
Carteiras     → Apple Pay (iOS) / Google Pay (Android) / Shop Pay
PayPal        → cross-border, opcional
```

Providers BR (ordem comum de uso):
- **Stripe** — internacional, PIX recente, ótima DX
- **Mercado Pago** — split, parcelamento, PIX nativo
- **Pagar.me** — split, white-label, marketplaces
- **Asaas / Iugu** — fintechs, recurring, fiscal
- **PagSeguro / Stone** — corporate

---

## Trust signals (essenciais em BR)

```
✓ SSL badge (cadeado + "compra segura")
✓ Formas de pagamento ícones (Visa, Master, Pix, etc) no footer
✓ Selo Reclame Aqui / Ebit (se tiver)
✓ "Frete grátis acima de R$X" (reduzir carrinho abandonado)
✓ "Garantia de devolução X dias"
✓ Reviews verificadas (5-estrelas + qtde)
✓ CNPJ + endereço físico no footer
✓ Suporte WhatsApp (quase obrigatório em BR)
✓ Política de privacidade + termos linkados
```

---

## Componentes recomendados

| Seção | Pool primário | Alternativa |
|---|---|---|
| Header e-com | shadcn custom + cart counter | - |
| Hero banner | `@animate/hero-*` | shadcn |
| Card produto | shadcn card + hover | `@scrollx/card-tilt` (premium) |
| Grid produtos | grid Tailwind | `@scrollx/expandable-cards` |
| Filtros sidebar | `shadcn/sheet` mobile + sidebar desktop | - |
| Variant picker | shadcn radio swatches | custom |
| Galeria PDP | `embla-carousel` ou `@scrollx/carousel` | - |
| Add-to-cart sticky | shadcn button + framer-motion | - |
| Cart drawer | `shadcn/sheet` | `shadcn/drawer` |
| Quantity stepper | shadcn input + buttons | custom |
| CEP input | input + autocomplete via API | - |
| Pagamento radio | shadcn radio group customizado | provider widget |
| Step indicator | custom + framer-motion | shadcn tabs hijacked |
| Order summary | shadcn card | - |
| Trust badges row | flex + svg icons | - |
| Review stars | lucide + custom | - |

> WebGL e efeitos pesados: NÃO em e-commerce (matam conversão em mobile lento).

---

## Erros típicos a evitar

```
✗ Frete só revelado no fim (BR especialmente sensível)
✗ Forçar criar conta antes de comprar (guest checkout obrigatório)
✗ PDP sem stock visível quando relevante
✗ Cart sem cupom (ou cupom escondido)
✗ Checkout mais que 3-4 steps
✗ Pagamento sem PIX em loja BR
✗ Sticky add-to-cart cobrindo conteúdo crítico
✗ Imagens não otimizadas (PDP é image-heavy → lazy + WebP/AVIF)
✗ Variant picker confuso (ex: cores como dropdown — usar swatches)
✗ Form de pagamento sem máscara (CPF, cartão, validade)
✗ Erro "tente novamente" sem dizer o que deu errado
✗ Confirmação de compra sem tracking number / próximos passos
✗ Carrinho abandonado sem retry (perde 70% das vendas)
```

---

## Performance (crítico em e-commerce)

- **LCP < 2.0s** em PDP (imagem do produto principal)
- **CLS = 0** (não pode ter shift quando galeria carrega)
- **Image optimization**: AVIF + WebP fallback, lazy abaixo da dobra, blur placeholder
- **Bundle**: pageviews altos, cada KB conta. Lazy load de carousel pesado
- **Search**: Algolia ou Meilisearch para busca semântica (não só LIKE)

---

## QA específico de e-commerce

Antes do code-reviewer:

- [ ] PDP carrega < 2.0s LCP
- [ ] Galeria swipe funciona em mobile (touch)
- [ ] Variant picker claro (cor/tamanho selecionados visíveis)
- [ ] Add-to-cart feedback imediato (toast + cart counter)
- [ ] Cart preview (sem ir pra página) — mini-cart hover ou drawer
- [ ] CEP autocomplete funciona
- [ ] Frete calculado ANTES do checkout final
- [ ] Cupom dá feedback (sucesso ou motivo de erro)
- [ ] Checkout funciona em mobile (campos não saem da tela)
- [ ] PIX gera QR code + copia/cola se Brasil
- [ ] Páginas legais linkadas (privacidade, termos, devolução)
- [ ] Trust badges presentes em PDP, cart, checkout
- [ ] Empty cart tem CTA pra continuar comprando
- [ ] Confirmação tem número do pedido + email enviado
