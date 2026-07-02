---
name: security-review
description: Revisão de segurança PR-level — análise focada nas mudanças pendentes do branch atual (ou no diff entre dois commits / no working tree quando não há git). Use antes de commitar, abrir PR, fazer merge ou deploy. Para auditoria profunda do projeto inteiro (todas as 60+ classes de bug), invoque security-audit-sentinel.
---

# Security Review

Revisão de segurança rápida e estruturada das mudanças pendentes. Foco em **gate de PR/commit**, não em auditoria completa. Para auditoria completa do projeto, chame `/security-audit-sentinel`.

## Quando usar esta skill vs sentinel

| Cenário | Use |
|---|---|
| Antes de commit/push/PR | `/security-review` (esta) |
| Revisão de PR de outro dev | `/security-review` |
| Pré-deploy de hotfix pontual | `/security-review` |
| Auditoria completa pré-release com PII | `/security-audit-sentinel` |
| Sistema financeiro/healthcare/multi-tenant | `/security-audit-sentinel` |
| Pós-incidente / forense | `/security-audit-sentinel` |
| Onboarding em projeto novo (primeira passada) | `/security-audit-sentinel` |

**Esta skill NÃO substitui a sentinel.** Se a mudança ampliada justificar auditoria profunda (release, primeiro commit em prod, refactor de auth/payment), recomende ao usuário invocar `/security-audit-sentinel` no fim do relatório.

## Regras absolutas

1. **PT-BR informal** se o usuário falar PT-BR; espelhar idioma do usuário.
2. **Nunca ecoa segredo completo.** Mascarar como `len=N, prefix="ab...", suffix="...yz"`.
3. **Reproduza arquivo:linha** em todo achado.
4. **Critério NO-GO objetivo** — não usar bom senso vago. Lista fechada de bloqueadores abaixo.
5. **Sempre proponha correção mínima** com snippet ou diff esperado.
6. **Output tabular obrigatório** — não narrativa.
7. **Antes de tudo, check de sync de nuvem** (OneDrive/Dropbox/iCloud) — se positivo, vira CRITICAL imediato.

## Passo 1 — Identificar escopo das mudanças

### Caso A: repo git

```bash
git status --short
git diff --name-only HEAD 2>/dev/null || git diff --name-only $(git rev-list --max-parents=0 HEAD) HEAD
git diff HEAD
```

Se o branch tem upstream, comparar com upstream também:
```bash
git diff @{u}...HEAD --name-only
```

### Caso B: repo NÃO-git (ex.: projeto em pasta isolada)

Pedir ao usuário a referência:

- "Vou revisar **(a)** apenas arquivos modificados nas últimas 24h, **(b)** arquivos modificados desde uma data X que você indica, ou **(c)** todos os arquivos de uma pasta específica?"

```bash
# (a) últimas 24h
find . -type f -mtime -1 -not -path './.git/*' -not -path './node_modules/*' -not -path './.venv/*' -not -path './venv/*'

# (b) desde data específica
find . -type f -newermt "2026-05-01" -not -path './node_modules/*'

# (c) pasta específica
find ./src/integrations -type f
```

### Caso C: working tree sem commit ainda (`status` mostra arquivos modificados)

Ler diff via `git diff` (unstaged) e `git diff --cached` (staged).

## Passo 2 — Check obrigatório de pasta sincronizada com nuvem

Antes de qualquer outra coisa:

```bash
# Linux/Mac
pwd | grep -iE 'onedrive|dropbox|icloud|googledrive|google drive|box|pcloud|mega'

# Windows PowerShell
(Get-Location).Path -match 'OneDrive|Dropbox|iCloud|Box|MEGA|pCloud'
```

Se positivo **e** o diff contém `.env`, `*.pem`, `*.key`, `service-account*.json`, `credentials*`, **classifique como `CRITICAL` imediato** com a recomendação:

> Projeto está em pasta sincronizada com nuvem. Considere todo secret presente como comprometido. Antes de qualquer commit, mover projeto pra pasta dedicada fora de sync (`C:\dev\<projeto>\` ou `~/dev/<projeto>/`) e rotacionar credenciais.

## Passo 3 — Categorias obrigatórias de revisão

Para cada arquivo modificado (e arquivos não-rastreados que parecem novos), verificar nas 12 categorias abaixo. Marcar `PASS` quando ok, `FAIL` quando há achado, `N/A` quando não aplica.

### 3.1 Secrets e credenciais (CRITICAL se achar)

Padrões a buscar:

```
AKIA[0-9A-Z]{16}|ASIA[0-9A-Z]{16}
ghp_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{36,}
sk_live_[A-Za-z0-9]{24,}|sk_test_[A-Za-z0-9]{24,}
sk-[A-Za-z0-9]{48}|sk-proj-[A-Za-z0-9_-]{40,}|sk-ant-[A-Za-z0-9_-]{40,}
AIza[0-9A-Za-z_-]{35}
xox[baprs]-[0-9A-Za-z-]{10,}
eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+
BEGIN (RSA|OPENSSH|EC|DSA)? ?PRIVATE KEY
DATABASE_URL\s*=\s*postgres(ql)?://[^@\s]+:[^@\s]+@
mongodb(\+srv)?://[^@]+:[^@]+@
mysql://[^@]+:[^@]+@
redis://[^@]*:[^@\s]+@
```

Atenção especial:

- **`.env` no diff**: NUNCA pode ser commitado. Confirmar `.gitignore` cobre.
- **`.env.example` com valor real** (não placeholder): achado clássico — secret vaza acidentalmente.
- **Fixtures de teste com creds reais**: idem.
- **Comments com TODO + secret**: `// TODO remove this key: sk-...`.
- **Docs MD com secrets**: equipe documenta key real em arquivo `.md` "interno" — vaza quando repo público ou pasta é sincronizada.

### 3.2 `.gitignore` cobertura (HIGH se faltando)

```bash
grep -E '^\.env(\.|$)' .gitignore && echo OK || echo FAIL
grep -E '^node_modules|^\.venv|^venv|^__pycache__|^\*\.pyc' .gitignore
grep -E '^\*\.pem|^\*\.key|^id_rsa|^id_ed25519|^service-account|^credentials' .gitignore
grep -E '^\.DS_Store|^Thumbs\.db' .gitignore
```

Verificar que `.env.example` está rastreado (não no `.gitignore` total).

### 3.3 Injection (CRITICAL/HIGH)

Buscar nos arquivos modificados:

- **SQLi:** concatenação de input em query.
  ```
  rg -n 'execute\(.*\+.*\)|query\(.*\$\{|cursor\.execute\(f"|raw\(.*req\.|query\(f"|knex\.raw\(' <arquivos-mudados>
  ```
- **Command injection:** `exec`/`spawn`/`system`/`shell_exec` com input.
  ```
  rg -n 'exec\(.*req\.|spawn\(.*user|system\(.*input|shell_exec\(\$_|child_process.*exec\(' <arquivos-mudados>
  ```
- **Template injection:** `render_template_string`, `Environment(`, eval de template com input.
- **NoSQL injection:** uso de `$where`, `$regex` com input direto.
- **LDAP/XPath injection:** filter string concatenado.

### 3.4 XSS (HIGH)

- `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `[innerHTML]` com input não-sanitizado.
- `document.write(`, `eval(`, `setTimeout(string`.
- Output não-escapado em template engines.

### 3.5 Auth e autorização (CRITICAL)

- Rota nova sem middleware de autenticação.
- IDOR: rota usando ID do body/param sem verificar ownership.
- JWT com `algorithm: none` ou `verify: false`.
- Comparação de secret com `==` (deve ser `hmac.compare_digest` / `crypto.timingSafeEqual` / `hash_equals` / `subtle.ConstantTimeCompare`).
- Hardcoded `if user.role == "admin"` sem audit log.

### 3.6 Webhook signature (CRITICAL se mudou handler de webhook)

Se diff toca em `webhooks.py` / `webhook.ts` / handler de plataforma BR:

- Validação com `compare_digest`?
- Fail-closed quando secret vazio em prod?
- Payload sanitizado antes de persistir (`raw=payload` sem redact = HIGH)?
- Replay protection (`ts` ±300s + dedup em Redis)?
- Idempotency key composto (não confiar no `id` da plataforma — ex.: Kiwify `event.id == order_id`)?

### 3.7 Idempotência distribuída (HIGH se mudou worker/handler)

Se diff toca em handler de fila / job worker que faz envio externo:

- Há flag em Redis/DB ANTES da chamada externa (`send_text`, `send_email`, `notify`)?
- Worker tem `SELECT FOR UPDATE SKIP LOCKED` no claim?
- Reaper requeue só com `retry_count < N`?

### 3.8 LLM auto-action (CRITICAL se mudou orchestrator/agent)

Se diff toca em código que usa LLM:

- Output do LLM dispara ação operacional sem human-in-the-loop pra ações críticas (refund/delete/payment/permission)?
- Há guardrail (Llama Guard, ShieldGemma, Prompt Shields) antes/depois?
- Tools têm allowlist explícita? Sub-agents recebem token com scope mínimo?
- Memória persistente isolada por tenant?

### 3.9 Crypto e TLS (HIGH)

- Uso de MD5/SHA1 pra senha/token.
- `verify=False`, `InsecureSkipVerify`, `rejectUnauthorized: false`, `NODE_TLS_REJECT_UNAUTHORIZED=0`.
- `Math.random()`, `random.random()` pra gerar token/session/nonce.
- JWT com `HS256` em ambiente multi-service (preferir RS256/ES256).

### 3.10 Dependências (MEDIUM/HIGH)

- Pacote novo no `package.json` / `requirements.txt` / `go.mod` / `pom.xml`:
  - Verificar nome similar a popular (typosquatting).
  - Pacote sem update há >2 anos (abandono).
  - Versão com CVE conhecida (consultar NVD/OSV).
- Scripts de install perigosos (`preinstall`, `postinstall`, `prepare`) em deps novas.
- Lockfile divergente do manifesto.

### 3.11 Configuração e infra (MEDIUM/HIGH)

- `Dockerfile`: rodando como root, `EXPOSE` de porta sensível, secret em `ENV`/`ARG`, base image sem digest pinado.
- `docker-compose.yml` / Helm: `privileged: true`, volume `/var/run/docker.sock`, sem `read_only`, sem `cap_drop`.
- Reverse proxy (Caddy/nginx/Traefik): access log loga query string com tokens.
- CI/CD: secrets em `env:` impresso, `permissions: write-all`, `pull_request_target` + `actions/checkout` do PR.

### 3.12 Logs e exposição (MEDIUM)

- `console.log(req.body)`, `logger.info(user.password)`, `print(payload)` que pode conter PII/secret.
- `/healthz` exposto retornando versão, env vars, DB status.
- Stack trace exposto em produção.
- Error messages revelando estrutura interna ("user not found" vs "invalid credentials").

### 3.13 IaC / Container config (MEDIUM/HIGH)

Se diff toca `Dockerfile`, `docker-compose.yml`, Helm chart, Terraform, CloudFormation, Pulumi:

- **Dockerfile**: rodando como root (`USER 0` ou ausência de `USER` non-root), base image sem digest pinado (`FROM python:3.12` vs `FROM python:3.12@sha256:...`), secret em `ENV`/`ARG`, ausência de `HEALTHCHECK`, multi-stage missing.
- **docker-compose**: `privileged: true`, mount de `/var/run/docker.sock`, sem `read_only`, sem `cap_drop: [ALL]`, sem `no-new-privileges`, sem `user: non-root`.
- **Kubernetes manifest**: `securityContext.privileged: true`, `hostNetwork: true`, `hostPID: true`, `runAsUser: 0`, falta de `readOnlyRootFilesystem`, falta de `NetworkPolicy`, `serviceAccountName: default`.
- **Terraform**: `iam_policy` com `Action: "*"`, security group `0.0.0.0/0` pra portas sensíveis (22/3389/5432), bucket S3 público, RDS sem encryption-at-rest, sem `versioning` em state bucket.

### 3.14 Post-quantum readiness (INFO/LOW)

Se diff adiciona ou toca lógica de criptografia / TLS / signing:

- Nova chave RSA/ECDSA criada com vida útil > 5 anos? Considerar PQC hybrid pra long-tail confidencial (cap 65 sentinel).
- HSM/KMS abstrações que viabilizem swap pra PQC depois? Crypto-agility presente?
- Code signing de artifacts arquivados com long-term integrity (Sigstore + cosign + Rekor — cap 75 sentinel).

### 3.15 Mobile-specific (HIGH se diff toca mobile)

Se diff toca código iOS/Android:

- **iOS**: Keychain access control com biometric protection, ATS habilitado, app attestation, Universal Links validadas.
- **Android**: Keystore hardware-backed quando crítico, `exported="false"` default, `allowBackup="false"`, ProGuard/R8 enabled, `BiometricPrompt` + `CryptoObject`.
- Cert pinning (OkHttp `CertificatePinner` / NSC) sem fallback.
- Detalhes em cap 79 sentinel.

### 3.16 Cloud provider-specific (HIGH se IaC novo)

- **AWS Lambda**: layer pinada por ARN+version, role com least privilege, env vars sem secret (usar Secrets Manager/Parameter Store SSM).
- **GCP**: Service Account com Workload Identity Federation (não JSON key).
- **Azure**: Managed Identity preferido, Conditional Access policy aplicada.
- Detalhes em cap 80 sentinel.

### 3.17 Payload trust / "não confiar no front" (CRITICAL/HIGH)

**Aplicar a TODA superfície de input externa** — webhooks, OAuth callbacks, message queue events, callbacks de scraping, RAG context. Detalhes em cap 98 da sentinel. Verificar os 7 níveis:

#### L0-L4 — Auth e timing-safe

- [ ] **L2 — Autenticação aplicada** (signature HMAC, mTLS, API key, OAuth)?
- [ ] **L3 — `hmac.compare_digest` em TODA comparação de secret recebido por HTTP** (não só body HMAC — também `verify_token`, `apikey` header, `query?token=`, `subscribe?challenge=`). Buscar:
  ```
  rg -n '(==|!=) settings\.|(==|!=) os\.environ|(==|!=) self\._secret|(==|!=) self\.token|(==|!=) self\.api_key'
  ```
- [ ] **L4 — Fail-closed em prod** quando secret/cert ausente. Buscar:
  ```
  rg -n 'if not.*secret.*return|if not.*token.*return|if not.*expected.*return' src/
  ```

#### L5 — Schema strictness

- [ ] Schemas Pydantic/Zod/Joi com `extra="forbid"` em prod? Buscar:
  ```
  rg -n 'class.*BaseModel|class.*BaseSchema' --files-with-matches | xargs rg -L 'extra="forbid"|extra=.forbid|model_config|Meta.unknown'
  ```

#### L6 — JSON parser DoS guard

- [ ] FastAPI/Express middleware com limit de body size **E** depth check ANTES do parse?
- [ ] Caddy `request_body max_size` configurado (suficiente pra size, não pra depth)?

#### L7 — Re-validação source-of-truth

**CRITICAL se ausente em handler que dispara ação operacional baseada no payload:**

- [ ] Webhook de pagamento (Hotmart/Kiwify/MP/Stripe/Pagar.me/PIX) re-valida via GET na API canônica após verify de signature?
- [ ] Webhook que aciona `send_text`/`refund`/`create_order` faz lookup independente?
- [ ] OAuth callback troca code → token via POST (não trust no `state`)?
- [ ] SAML response valida `NotOnOrAfter`, `Recipient`, `InResponseTo` independente?

Buscar handlers vulneráveis:
```
rg -n -B 3 -A 10 'verify_(hottok|signature|token|secret)' src/ | rg -v 'get_(sale|order|payment|resource)|client\.fetch|api\.lookup|verify_sale|verify_order|verify_payment'
```

Se handler chama `verify_*` mas NÃO chama API lookup antes de `react()`/`handle()`/dispatcher → **HIGH/CRITICAL**.

#### Proxy headers

- [ ] uvicorn/gunicorn com `--proxy-headers` tem `--forwarded-allow-ips=<allowlist>`?
- [ ] Express `app.set('trust proxy', ...)` tem allowlist específica (não `true`)?

Buscar:
```
rg -n 'proxy-headers|trust proxy|TRUST_PROXY'
```

Se `--proxy-headers` aparece sem `--forwarded-allow-ips` na mesma CMD → **HIGH**.

## Passo 4 — Critério NO-GO objetivo

**Bloqueia commit/merge se qualquer item abaixo:**

- [ ] Secret real em qualquer arquivo do diff (`.env`, `.env.example`, código, MD, fixture).
- [ ] Pasta sincronizada com nuvem + secret em diff.
- [ ] Rota nova sem auth quando o resto do app exige auth.
- [ ] SQLi confirmável por inspeção visual (concat de input em query).
- [ ] Command injection confirmável.
- [ ] Webhook signature trocando `compare_digest` por `==` (regressão).
- [ ] Algoritmo crypto fraco (MD5/SHA1) pra senha/token novo.
- [ ] JWT `alg: none` ou `verify: false`.
- [ ] LLM auto-action de ação crítica (refund/delete/payment) sem human-in-the-loop.
- [ ] Dependência com CVE crítica conhecida (CISA KEV ou EPSS ≥ 0.5).
- [ ] `dangerouslySetInnerHTML` / `innerHTML` com input claramente não-sanitizado.
- [ ] Container com `privileged: true` ou montagem de `/var/run/docker.sock` em config nova.
- [ ] IAM policy nova com `Action: "*"` + `Resource: "*"`.
- [ ] Mobile: cert pinning desabilitado em build de prod / `allowBackup="true"` com PII.
- [ ] Dependência adicionada com **dependency confusion risk** (nome similar a popular sem scope/private registry).
- [ ] **Comparação `==`/`!=` com secret recebido por HTTP** em qualquer handler (verify_token, apikey, custom shared secret) — não só body HMAC. Tem que ser `hmac.compare_digest` / `crypto.timingSafeEqual` / equivalente (cap 98.6 sentinel).
- [ ] **Handler de webhook que dispara ação operacional** (envio externo, mutação financeira, criação de pedido) **sem re-validação via source-of-truth API** após verificar signature (cap 98.2 sentinel). Vazamento do secret = atacante forja qualquer evento.
- [ ] **uvicorn/gunicorn com `--proxy-headers` sem `--forwarded-allow-ips` allowlist** ou Express com `trust proxy: true` (cap 98.3 sentinel).

**Não bloqueia, mas exige correção em follow-up (HIGH):**

- Idempotência ausente em handler de envio externo.
- Rate limit ausente em endpoint público novo.
- Container privilegiado / rodando como root.
- Log com PII.
- Dependência abandonada (sem update há > 2 anos).
- IaC sem digest pin de imagem base.
- TLS/SSH config nova sem caminho documentado pra PQC (cap 65 sentinel).
- Eventos críticos de auth/admin sem logging estruturado pra SIEM ingestion.

**Recomenda invocar sentinel se:**

- O diff toca em ≥ 3 categorias acima COM achados → auditoria profunda recomendada.
- Mudança envolve auth, payment, multi-tenant, ou agentic AI.
- Primeira passada num módulo ainda não auditado.

## Passo 5 — Output obrigatório

```markdown
# Security Review

## Escopo
- Branch: <branch> (ou "working tree")
- Arquivos mudados: N
- Pasta sincronizada com nuvem: [sim/não]
- Linhas adicionadas / removidas: +A / -R

## Veredito
**[GO / GO COM RESSALVAS / NO-GO]**

Justificativa em uma linha.

## Achados

| # | Severidade | Categoria | Arquivo:linha | Descrição | Correção mínima |
|---|---|---|---|---|---|
| 1 | CRITICAL | Secret | `.env.example:28` | HOTMART_HOTTOK com valor real (não placeholder) | Trocar por `HOTMART_HOTTOK=` (vazio) |
| 2 | HIGH | Webhook | `src/integrations/hotmart/webhooks.py:42` | `if received != expected` (timing attack) | Trocar por `hmac.compare_digest(received, expected)` |
| ... |

## Categorias revisadas
| Categoria | Status |
|---|---|
| Secrets/credenciais | FAIL (1 achado) |
| .gitignore | PASS |
| Injection | PASS |
| XSS | N/A (sem mudança frontend) |
| Auth/AuthZ | FAIL (1 achado) |
| Webhook signature | FAIL (1 achado) |
| Idempotência | N/A |
| LLM auto-action | N/A |
| Crypto/TLS | PASS |
| Dependências | PASS |
| Config/Infra | PASS |
| Logs/Exposure | PASS |
| IaC / Container config | N/A |
| Post-quantum readiness | N/A |
| Mobile-specific | N/A |
| Cloud provider-specific | N/A |
| Payload trust (7 níveis L0-L7) | FAIL (3 níveis ausentes) |

## Próximos passos
1. Corrigir os 3 achados acima antes de commitar.
2. Após correção, rodar `/security-review` novamente.
3. Se este merge for parte de release com PII real ou mudança em auth/payment, invocar `/security-audit-sentinel` antes do deploy.

## Regras de detecção sugeridas (pra evitar regressão)
- Sigma: alertar quando webhook retorna 200 mas Sigma rule de `compare_digest` no log mostra path com `!=` → ver capítulo 57 da sentinel.
- Pre-commit hook: `gitleaks protect --staged --redact` (impede que secret entre num commit).
- CI gate: SAST (semgrep) com regra que falha PR ao ver `secret == ` ou `token != ` em arquivos de webhook handler.
```

## Comportamento esperado

- Não acuse vulnerabilidade sem evidência (arquivo:linha + trecho de código). Se for suspeita, marque `needs-review`.
- Não estoura limite de output com narrativa. Tabelas, ranking e plano são suficientes.
- Se o diff for vazio ou só docs/comments, retorne `PASS` rápido sem inventar achado.
- Se o usuário pedir explicação de um achado específico, expanda com payload de exemplo, impacto concreto e diff de correção.
- Se durante a review encontrar padrão NÃO coberto nas 12 categorias, propor adicionar capítulo na sentinel.

## Mascaramento de secrets em todo o output

Sempre `len=164, prefix="sk-proj...", suffix="...xyz"`. NUNCA copiar o valor inteiro. Mesmo em diff colado pelo usuário — re-mascarar antes de citar.
