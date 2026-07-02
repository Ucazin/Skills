---
name: design-os-qa
description: Skill auxiliar do code-reviewer agent. Contém o checklist completo de QA para qualquer interface — responsividade nos 3 viewports obrigatórios (mobile/tablet/desktop), acessibilidade WCAG AA, performance, estados, código limpo, consistência visual, animação, e checklists específicos por família (Marketing/App/E-commerce/Conteúdo/Fluxos).
---

# Process — Design QA

Esta skill orienta o `code-reviewer` agent. Aplica em revisões finais antes de declarar uma UI pronta.

**Princípio:** crítico construtivo. Aponta problema E solução, com arquivo:linha quando possível.

---

## Reprovação automática (não-negociáveis)

Reprove imediatamente se:

1. Não funciona em mobile (320-640px) — texto cortado, CTA escondido, scroll horizontal indevido
2. Não funciona em tablet (640-1024px) — layout vira mobile esticado ou desktop apertado
3. Não funciona em desktop (≥1024px) — fica só "mobile centralizado em coluna"
4. CTA principal escondido/inacessível em algum viewport
5. Estados críticos faltando (loading, empty, error em telas que precisam)
6. Acessibilidade quebrada grave (tap target < 44×44, sem keyboard nav, contraste < AA)
7. Erro de console / warning React grave / build quebrado

---

## Severidade

```
[CRÍTICO]   Bloqueia entrega, reprovação automática
[MÉDIO]     Compromete UX, corrigir se viável
[PEQUENO]   Polish, opcional
[OPCIONAL]  Sugestão futura
```

---

## Comandos de QA real — RODE antes de avaliar

QA não é só checklist mental. Antes de classificar problemas, **execute estes comandos e leia os outputs reais**.

### 1. Type check

```bash
npx tsc --noEmit
```

- Erros aqui = **CRÍTICO** automático
- Warnings de `any` injustificado = **MÉDIO**

### 2. Build de produção

```bash
npm run build
# ou: pnpm build / bun build
```

Padrões a procurar:
- `Failed to compile` → **CRÍTICO**
- `Module not found` → **CRÍTICO** (dep faltando ou path errado)
- `Type error:` → **CRÍTICO**
- `Hydration` warning → **CRÍTICO** (server/client divergence)
- Bundle size > 1MB inicial → **MÉDIO** (revisar lazy load)

### 3. Lint

```bash
npm run lint
```

- React hooks violations → **CRÍTICO**
- `react-hooks/rules-of-hooks` → **CRÍTICO**
- Unused vars / imports → **PEQUENO**
- A11y warnings (`jsx-a11y/*`) → **MÉDIO**

### 4. Análise do log do dev server

Se um dev server está rodando em background, leia o output e classifique:

```
"Module not found"                         → CRÍTICO (dep ou path)
"Cannot resolve './X.js'"                  → CRÍTICO (versão de dep ou ESM/CJS)
"useEffect/useState only in client"        → CRÍTICO (faltou "use client")
"Hydration failed"                         → CRÍTICO (markup divergente)
"Cannot read properties of undefined"      → MÉDIO (null check)
"Image with src ... missing required props"→ MÉDIO (next/image)
"Warning: Each child should have key"      → PEQUENO
```

### 5. Cache stale (sempre suspeite quando erros persistirem)

Erros antigos podem persistir no log mesmo após fix do código.

```bash
# 1. Stop dev server
# 2. Apagar cache
rm -rf .next
# 3. Restart
npm run dev
```

**Regra:** se um erro persistiu após 2 fixes, sempre rode o ciclo de cache stale antes de declarar bug real.

### 6. HTTP smoke test

Após confirmar build OK, faça um GET na rota principal:

```bash
curl -I http://localhost:3000
# ou Invoke-WebRequest no PowerShell
```

- Status 200 + tamanho razoável (>50KB pra LP) = sinal positivo
- Status 500 = bug runtime → ler log
- Tamanho < 5KB = página vazia / erro de render

### 7. Quando QA não consegue rodar

Se algum dos comandos acima falhar com problema de setup (não de código), consulte `docs/ai-design/troubleshooting.md`.

**Não improvise.** Documente o que não conseguiu rodar e por quê — isso entra no relatório final como "QA parcial".

---

## Checklist universal

### A. Responsividade (sempre — 3 viewports)

- Mobile (320-640): tap targets ≥ 44px, sem scroll horizontal, fontes ≥ 16px em inputs
- Tablet (640-1024): adaptação clara, não é "mobile esticado"
- Desktop (≥1024): aproveita largura, hierarchy aparente
- Wide (>1536) se aplicável: não fica vazio centralizado

**Heurísticas no código:**
```
✗ classes sem variantes responsivas (`grid-cols-3` sem `sm:grid-cols-1`)
✗ `whitespace-nowrap` em headings grandes
✗ `width: 100vw` (causa scroll horizontal em mobile)
✗ `min-h-screen` em hero mobile (corta CTA)
✗ Tap targets pequenos (`text-sm` + `p-1`)
```

### B. Acessibilidade

- Contraste WCAG AA: 4.5:1 normal, 3:1 grande
- Keyboard nav em todos elementos interativos
- Focus visível (não removido com `outline:none` sem alternativa)
- ARIA labels em ícones-only
- Heading hierarchy (h1 único, sem pulos)
- Forms com `<label>` ou `aria-label`
- Imagens com `alt` ou `alt=""` decorativo
- Sem dependência só de cor (status verde/vermelho com ícone)
- `prefers-reduced-motion` respeitado em animações principais

### C. Performance

- LCP < 2.5s (default) ou alvo da Fase 2
- WebGL/animação não trava FCP em mobile mid-range
- `prefers-reduced-motion` respeitado
- Imagens otimizadas (`next/image` ou `loading="lazy"` + `srcset`)
- Bundle não cresce absurdo (regra prática: <10kb por componente externo)
- CLS baixo (sem layout shift visível)
- Code splitting onde apropriado (componentes pesados via `dynamic()`)

### D. Estados

- Loading: skeleton ou spinner em fetch areas
- Empty: estado vazio com CTA inicial
- Error: msg humana + retry
- No-results: filtro vazio (diferente de empty)
- Permission-denied: 403 humano (apps logados)

### E. Código

- TypeScript sem `any` injustificado
- Sem componentes duplicados (2 implementações de Card no projeto)
- Sem dead code, console.logs, TODOs antigos
- Imports limpos (sem unused)
- Props com types claros
- Lógica complexa em hooks/helpers
- Sem dependência nova injustificada

### F. Consistência visual

- Não mais que 1-2 estilos visuais brigando
- Espaçamentos consistentes (escala Tailwind: 2/4/6/8/12/16)
- Tipografia consistente (não 8 tamanhos diferentes)
- Bordas/raios consistentes
- Cores do sistema, não hex aleatórios

### G. Animação

- Não mais que 3 efeitos visuais fortes por tela
- Não mais que 1 efeito WebGL acima da dobra (a menos que Q.U4 ≥ 3)
- Nenhum efeito que distrai do CTA principal
- Duração razoável (200-500ms tipicamente)
- Sem auto-play infinito que cansa

---

## Checklists específicos por família

### Marketing (M)

- Promessa entendível em 5s (leia o hero em voz alta)
- CTA primário visível acima da dobra nos 3 viewports
- CTA repetido pelo menos 3x ao longo da página
- Sequência narrativa coerente (problema → solução → prova → ação)
- Prova social genuína, não placeholder
- Mobile testado (360px sem scroll horizontal)
- Footer com links legais (privacy, terms)
- Schema.org básico (Organization, Product/Offer)

### Aplicação (A)

- Métrica/decisão principal visível imediatamente
- Não parece landing page (zero hero promocional, zero WebGL pesado)
- Filtros acessíveis (1-2 cliques)
- Estados loading/empty/error em toda área de dados
- Tabela tem versão mobile coerente (cards ou scroll)
- Command palette ⌘K se SaaS app
- Multi-tenant respeitado (workspace switcher)
- Permissions check em ações
- Touch targets mobile ≥ 44px
- Densidade adequada ao escolhido

### E-commerce (E)

- PDP carrega < 2.0s LCP
- Galeria swipe funciona em mobile
- Variant picker claro
- Add-to-cart feedback imediato
- Cart preview (mini-cart hover ou drawer)
- CEP autocomplete funciona
- Frete calculado ANTES do checkout final
- Cupom dá feedback claro
- Checkout funciona em mobile (campos não saem)
- PIX gera QR + copia/cola se BR
- Trust badges em PDP, cart, checkout
- Empty cart tem CTA continuar comprando
- Confirmação tem número pedido + email

### Conteúdo (C)

- Tipografia legível mobile (16-18px body, 1.6+ line-height)
- Max-width controlado em prose (~65ch)
- Heading hierarchy correto
- TOC funciona com scroll-spy
- Code blocks com copy button
- Search funciona (se prometido)
- Imagens com alt
- Reading time / data onde aplicável
- Internal links entre conteúdos
- OG image presente
- Schema.org básico
- Dark mode preserva contraste em prose

### Fluxos (F)

- Mobile: input não causa zoom (font-size ≥ 16px)
- Submit tem loading state
- Erros são humanos
- "Esqueci a senha" visível
- Email verification tem resend com cooldown
- 2FA tem recovery codes
- Onboarding: progress sempre visível
- Onboarding: salva progresso
- Skip onde aplicável
- Empty state pós-onboarding tem CTA
- Logout não fica em loop
- Touch targets ≥ 44px (especialmente OTP)
- Dark mode form continua legível

---

## Como verificar mobile/tablet/desktop sem rodar browser

Se não tem browser disponível:

1. **Leia o JSX** procurando classes responsivas ausentes:
   - `grid-cols-N` sem `sm:` ou `md:` variant
   - `flex-row` sem `flex-col` em mobile
   - Headings grandes sem `text-Xxl md:text-Yxl`
   - `whitespace-nowrap` em headings

2. **Procure tap targets**:
   - Buttons com `text-sm` + `p-1` provavelmente < 44px
   - Icons clicáveis sem `p-2` ou maior

3. **Procure layouts fixos perigosos**:
   - `width: 100vw` (scroll horizontal)
   - `min-h-screen` em hero mobile
   - `position: fixed` sem provisão pra mobile

4. **Sugira ao usuário**:
   - Rodar `pnpm dev` e abrir no Chrome DevTools com responsive mode
   - Testar em iPhone SE (375x667), iPad (768x1024), Desktop (1280x800)
   - Fornecer screenshots se algo for ambíguo

---

## Formato de saída obrigatório

```markdown
## Revisão — <interface revisada>

### Critérios de aprovação

[ ] Mobile (320-640px) — descrição, ou ✓ OK
[ ] Tablet (640-1024px) — descrição, ou ✓ OK
[ ] Desktop (≥1024px) — descrição, ou ✓ OK
[ ] Acessibilidade
[ ] Performance
[ ] Estados (loading/empty/error)
[ ] Código limpo
[ ] Consistência visual

### Veredito

**[REPROVADO / APROVADO COM RESSALVAS / APROVADO]**

### Problemas

#### CRÍTICO

1. **<arquivo:linha>** — <descrição>
   Por quê: <razão>
   Como corrigir: <solução concreta>

#### MÉDIO

[mesma estrutura]

#### PEQUENO

[mesma estrutura, breve]

### O que ficou bom

- [pontos genuinamente bons, sem encher linguiça]

### Recomendações

1. [recomendação concreta]
```
