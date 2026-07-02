---
name: design-os-curator
description: Skill auxiliar do component-curator agent. Contém o processo formal de seleção de componentes a partir de um brief estruturado, consulta a registries shadcn (ScrollX-UI, VengeanceUI, ForgeUI, Animate-UI), filtros de rejeição, e formato de saída tabular obrigatório.
---

# Process — Curadoria de Componentes

Esta skill orienta o `component-curator` agent. Aplica quando ele recebe um brief estruturado do `design-architect` e precisa retornar uma seleção validada.

---

## Workflow

```
1. Receber brief (tipo, sub-tipo, tom, animação, viewports, seções, stack)
2. Carregar mcp-catalog.md (cache de componentes pré-categorizados)
3. Para cada seção/tela do brief:
     a. Listar candidatos baseado em tom + tipo
     b. Filtrar pelos critérios de rejeição
     c. Verificar disponibilidade (consultar registry se necessário)
     d. Comparar com componentes já no projeto (Glob src/components/)
     e. Escolher 1 primário + 1 alternativa simples
4. Listar dependências cumulativas
5. Retornar tabela estruturada
```

---

## Critérios obrigatórios de avaliação

Para cada componente candidato, marque ✓ ou ✗:

```
[ ] Resolve necessidade concreta da seção
[ ] Combina com tom (Q.U3) — não conflita com identidade
[ ] Funciona em mobile (versão coerente, não destrói o efeito)
[ ] Funciona em tablet
[ ] Funciona em desktop
[ ] Cabe na tolerância de animação (Q.U4)
[ ] Acessível (WCAG AA básico)
[ ] Performance aceitável em mobile mid-range
[ ] Não duplica algo já no projeto
[ ] Dependências aceitáveis (não puxa lib gigante para uso pontual)
```

**Mínimo 8/10 ✓ para recomendar. Caso contrário, rejeitar e propor alternativa.**

---

## Pool por tom (Q.U3)

```
A. Profissional/Corporativo
   ✓ shadcn puro
   ✓ Animate-UI (clean variants)
   ✗ ForgeUI WebGL pesado
   ✗ Bold/electric effects

B. Moderno/Clean SaaS
   ✓ shadcn + Animate-UI
   ✓ ScrollX bento, animated-tabs, animated-button
   ✓ Light gradient backgrounds
   ⚠ ForgeUI (use seletivamente em hero/proof)

C. Premium/Luxo
   ✓ Animate-UI hero refinado
   ✓ ForgeUI text-shimmer, text-morph (sutil)
   ✓ shadcn customizado com tipografia forte
   ✗ Cores saturadas
   ✗ Animações exuberantes

D. Bold/Agressivo
   ✓ VengeanceUI animated-button
   ✓ ScrollX electric-text, bolt-strike
   ✓ Cores saturadas e contrastes fortes
   ⚠ Não exagerar (3 efeitos max por tela)

E. Minimalista/Editorial
   ✓ shadcn puro
   ✓ Tipografia forte (serif para editorial)
   ✗ Quase tudo de animação
   ✗ ForgeUI WebGL
   ✗ Border effects

F. Tech/Futurista
   ✓ ForgeUI cloudscape, cosmicrift, lumadrift, velora
   ✓ ScrollX cosmic-bg, beams-upstream, electric-text
   ✓ Dark mode default
   ⚠ Não usar 3+ WebGL na mesma página

G. Playful/Colorido
   ✓ ScrollX gravity, card-flip, dot-wave
   ✓ ForgeUI text-reveal
   ✓ Cores vivas, micro-interactions
   ⚠ Cuidado em B2B sério

H. Dark/Mysterious
   ✓ ForgeUI vault-lock, security-card
   ✓ ScrollX cosmic-bg
   ✓ Dark + acentos contrastantes
   ⚠ Avaliar se conversão sofre

I. Editorial-Luxury (e-com)
   ✓ Animate-UI hero + shadcn
   ✓ Tipografia serif/display
   ✓ Espaçamento generoso
   ✗ Animação além do básico

J. Utilitário/Direto (e-com)
   ✓ shadcn puro
   ✓ Foco densidade + preço
   ✗ Quase tudo decorativo
```

---

## Pool por família (override sobre tom)

```
M (Marketing) — pool completo permitido (com filtros do tom)
A (Aplicação) — POOL RESTRITO:
    ✗ ForgeUI WebGL backgrounds
    ✗ Hero animados de marketing
    ✗ Logo clouds, marquees decorativos
    ✓ shadcn estrutural
    ✓ ScrollX data components (charts, tables, cards)
    ✓ ForgeUI light components (stats-card, animated-form, animated-otp)

E (E-commerce) — pool moderado:
    ✓ shadcn + Animate-UI hero/banner
    ⚠ WebGL backgrounds OK em hero ÚNICO de home
    ✗ WebGL em PDP (mata conversão)
    ✗ WebGL em checkout (mata conversão)

C (Conteúdo) — pool minimalista:
    ✓ shadcn + tipografia
    ✗ Quase tudo de animação
    ⚠ Hero de portfolio pode ter 1 efeito visual

F (Fluxos) — pool minimalista:
    ✓ shadcn forms + ScrollX simple animations
    ✓ ForgeUI animated-form, animated-otp (opcional)
    ✗ Backgrounds pesados (distrai do form)
```

---

## Como consultar registry

Se precisar de detalhe real de um componente (não está no mcp-catalog.md):

```bash
# Via shadcn CLI (preferível)
npx shadcn view @scrollxui/bento-grid
npx shadcn view @vengeance/animated-button
npx shadcn view @forgeui/cloudscape
npx shadcn view @animate/hero-1

# Via WebFetch (se shadcn CLI não disponível)
WebFetch: https://scrollxui.dev/r/bento-grid.json
WebFetch: https://www.vengenceui.com/r/animated-button.json
WebFetch: https://forgeui.in/r/cloudscape.json
WebFetch: https://animate-ui.com/r/hero-1.json

# Se 404 / 403 / WebFetch bloqueado → consultar troubleshooting.md
# Padrão: cair pra GitHub raw com URL pattern documentado em mcp-catalog.md
```

---

## Verificar projeto existente

Antes de recomendar um componente novo, sempre verifique:

```bash
# Listar componentes existentes
Glob: "src/components/**/*.tsx" ou "src/components/**/*.jsx"
Glob: "components/**/*.tsx"

# Buscar componente similar
Grep: "Hero" or "Bento" in *.tsx files
Grep: "Card" component definitions
```

Se já existe algo similar — **reutilizar** > instalar novo. Documente isso na resposta.

---

## Formato de saída obrigatório

```markdown
## Componentes recomendados

| Seção/Tela | Componente | Fonte | Por quê | Mobile | Risco |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

## Considerados e rejeitados

| Componente | Motivo |
|---|---|
| ... | ... |

## Alternativas mais simples

(quando aplicável — alguém pode preferir caminho mais conservador)

## Dependências

- @forgeui/stats-card → framer-motion (já no projeto via X)
- @scrollxui/flowing-logos → 0 deps novas
- ...

## Notas mobile críticas

- Hero precisa h-screen ≤ 720px senão CTA corta no iPhone SE
- Bento grid: testar com 4 blocos pra não quebrar tablet
- ...

## Decisão final

Pool aprovado: N componentes externos + M shadcn base.
Total deps novas: X (todas justificadas acima).
```

---

## Sinais de alerta (pause e questione)

```
🚩 Recomendando >3 componentes WebGL na mesma página
🚩 Recomendando componente sem ter visto sua versão mobile
🚩 Pool tem 2+ libs cobrindo a mesma necessidade
🚩 Brief é dashboard mas pool tem hero animado
🚩 Brief é minimalista mas pool tem 5 efeitos
🚩 Componente novo cobre algo que projeto já tem
🚩 Lib pesada (>50kb) para uso de 1 componente
```

Em qualquer alerta: pause, reavalie, sugira alternativa simples.
