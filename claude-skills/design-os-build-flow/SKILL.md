---
name: design-os-build-flow
description: Use após o intake quando o tipo for família F (Fluxos) — Auth (login/signup/recovery) ou Onboarding (primeiro uso/setup). Telas de fluxo são curtas mas críticas — fricção mata. Foco em mobile, mensagens claras, recovery paths.
---

# Build Flow — Auth e Onboarding

Fluxos são curtos. Cada fricção custa um abandono. Cada erro mal-explicado custa um suporte.

**Princípio:** path of least resistance. Estado claro a cada passo. Recovery sempre possível.

---

## Blueprint por sub-tipo

### F1 — Auth (login / signup / recovery)

#### Layout 1: Split (recomendado para SaaS)

```
┌─────────────────┬───────────────────┐
│  Visual /       │  Form             │
│  Brand          │  ├── Logo         │
│  Quote /        │  ├── Heading      │
│  Visual         │  ├── Social auth  │
│  context        │  ├── Divider "or" │
│                 │  ├── Email + pass │
│                 │  ├── Submit       │
│                 │  └── Footer links │
└─────────────────┴───────────────────┘
```

#### Layout 2: Centered card (clean, minimalista)

```
        ┌─────────────────┐
        │  Logo           │
        │  Heading        │
        │  Subheading     │
        │                 │
        │  Social auth    │
        │  Divider        │
        │  Form           │
        │  Submit         │
        │  Footer links   │
        └─────────────────┘
```

#### Estados de tela

```
1. Login (email + senha OU magic link)
2. Signup (campos progressivos)
3. Forgot password (email)
4. Reset password (token + new password)
5. Email verification (waiting + resend)
6. 2FA challenge (se habilitado)
7. SSO redirect (loading state)
8. Error (msg humana + retry)
```

### F2 — Onboarding

```
Welcome screen
  ├── Saudação personalizada
  ├── Visão do que vem a seguir
  └── CTA "Vamos começar"

Steps (progresso visível)
  ├── Step 1: Identificação básica (nome, foto, time)
  ├── Step 2: Contexto / personalização (objetivos, persona)
  ├── Step 3: Setup / configuração (workspace, permissões)
  ├── Step 4: Convite team (opcional)
  ├── Step 5: Conexões / integrações (opcional)
  └── Step N: Sample data ou tutorial

Confirmação
  ├── Success state
  ├── Próximo passo (CTA pra app)
  └── Recursos de ajuda (docs, suporte)
```

Variantes:
- **Tour interativo**: overlay + tooltips guiando ações reais
- **Checklist gamificado**: lista persistente até completar
- **Empty-state-driven**: app vazio com tooltips contextuais conforme uso
- **Video + setup**: vídeo curto + form mínimo

---

## Padrões responsivos

### Auth split
- Mobile: visual ESCONDE ou some pequeno topo, form full-screen vertical
- Tablet: visual reduz pra ~30%, form expande
- Desktop: 50/50 ou 60/40 (form maior)

### Auth centered card
- Mobile: card full-width com padding, max-w controlado (320-360px)
- Tablet: card centralizado max-w-md
- Desktop: card max-w-md ou max-w-lg, vertical centered

### Onboarding steps
- Mobile: step ocupa tela inteira, progress no topo
- Tablet: card centralizado com progress visível
- Desktop: card max-w-xl, sidebar de steps OU progress horizontal

### Forms
- Mobile: campos stack, labels acima, submit full-width
- Desktop: stack ainda (forms verticais convertem melhor)

---

## Princípios de auth

```
✓ Email-first é regra: pedir email primeiro, depois senha (ou magic link)
✓ Magic link reduz fricção (sem senha pra esquecer)
✓ Social auth no topo (Google, GitHub principais)
✓ Mostrar/esconder senha (eye icon)
✓ Validação inline: feedback imediato (formato email, força senha)
✓ Erro humano: "Credenciais inválidas" > "Erro 401"
✓ "Esqueci a senha" sempre visível
✓ Lembrar email após signup (não pedir digitar de novo)
✓ Capslock warning em campo senha (se ativo)
✓ Rate limit feedback ("Tente novamente em X min")
✓ Botão submit com loading state
✓ Email verification com resend (com cooldown)
✓ 2FA com fallback (recovery codes)
✓ Logout claro (não esconder)
```

---

## Princípios de onboarding

```
✓ Progress sempre visível (1/5, 2/5...)
✓ Pode pular onde possível (default: skip visível em opcional)
✓ Salva progresso (volte amanhã, continua de onde parou)
✓ Sample data ou tutorial > "tela vazia"
✓ Tempo de conclusão honesto ("2 minutos")
✓ Personalização > generalização (perguntar persona ajusta product)
✓ Convite team opcional (não bloquear quem usa solo)
✓ Confirmação de sucesso explícita
✓ Empty-state com call-to-action claro pós-onboarding
✓ Mobile: 1 step = 1 tela (não scroll vertical longo)
```

---

## Componentes recomendados

| Seção | Pool primário | Notas |
|---|---|---|
| Auth form | `shadcn/form` + react-hook-form + zod | Validação inline |
| Input password | shadcn input + toggle visibility | Eye icon |
| Social auth buttons | shadcn button + provider icons | Google, GitHub, etc |
| OTP input | `@forgeui/animated-otp` ou shadcn input-otp | 6 dígitos |
| Magic link UI | shadcn alert + email + countdown | "Verifique seu email" |
| 2FA challenge | shadcn input-otp | TOTP code |
| Step indicator | custom + framer-motion | Progress bar ou dots |
| Onboarding card | shadcn card | Step container |
| Form animado | `@forgeui/animated-form` (opt-in) | Para premium feel |
| Welcome / success | shadcn card + lucide icon + confetti opt | - |
| Email verify | shadcn alert + resend button | Cooldown timer |

Providers de auth (geralmente trazem UI):
- **Clerk** — UI completa, integração shadcn
- **Supabase** — UI customizável, hosted
- **Auth0** — universal login, customizável
- **NextAuth.js** — backend only, UI custom
- **Firebase** — UI completa, custom possível
- **WorkOS** — enterprise SSO/SAML

> Quando usar provider: usar UI deles ou customizar via callbacks.

---

## Erros típicos a evitar

### Auth

```
✗ Form pedindo nome+sobrenome+empresa+telefone no signup (10% concluem)
✗ Senha com 8 regras impossíveis de lembrar
✗ "Email já existe" sem oferecer "fazer login"
✗ Erro genérico "Algo deu errado" sem instrução
✗ Login redireciona pra dashboard com loading >3s sem feedback
✗ 2FA sem recovery codes (usuário fica preso)
✗ Magic link expira em 5 min sem aviso
✗ Mobile: input zoom no foco (use font-size 16px+)
✗ Capslock sem aviso em senha
✗ Submit sem loading state (usuário clica 5x)
```

### Onboarding

```
✗ 12 steps obrigatórios (taxa de conclusão despenca após 5)
✗ Não permitir pular nenhum step
✗ Sem progress visível (usuário não sabe quanto falta)
✗ Não salva progresso (perde tudo se sair)
✗ Sample data ausente (chega na app vazia)
✗ Mobile: step com scroll longo (deveria ser tela única)
✗ Convite team obrigatório pra solo user
✗ Tour invasivo que cobre conteúdo principal
```

---

## QA específico de fluxos

Antes do code-reviewer:

- [ ] Mobile: input não causa zoom (font-size ≥ 16px ou viewport meta correto)
- [ ] Submit tem loading state visível
- [ ] Erros são humanos (não códigos)
- [ ] "Esqueci a senha" visível
- [ ] Email verification tem resend com cooldown
- [ ] Magic link tem fallback se expirar
- [ ] 2FA tem recovery codes mostrados/baixáveis
- [ ] Onboarding: progress sempre visível
- [ ] Onboarding: salva progresso (refresh não perde)
- [ ] Skip onde aplicável (opcional não bloqueia)
- [ ] Empty state pós-onboarding tem CTA claro
- [ ] Logout funciona (não fica em loop)
- [ ] Provider integrado (Clerk/Supabase/etc) — fluxo testado end-to-end
- [ ] Touch targets mobile ≥ 44px (especialmente OTP digits)
- [ ] Dark mode: form continua legível
