# Security checklist (review-time)

> Derivata da OWASP Top 10 2021 + practice consolidate. Da applicare a ogni
> file modificato durante review.

## OWASP Top 10 → Check applicabili

### A01: Broken Access Control

- [ ] Endpoint protetto ha `@PreAuthorize` o filter equivalente
- [ ] Tenant isolation: query filtrata per `tenant_id` / `user_id` da JWT,
  non da request param
- [ ] No IDOR: parametri path validati come pertinenti all'utente autenticato

### A02: Cryptographic Failures

- [ ] Password hashed con bcrypt/argon2 (NO MD5, NO SHA1, NO SHA256 raw)
- [ ] JWT firmato (HS256 ≥ 256-bit key o RS256)
- [ ] TLS enforced (no http:// in URL hardcoded)
- [ ] Secret in env var, mai in code (`grep -rE "API_KEY|secret|password" src/`)

### A03: Injection

- [ ] SQL parametrized (`?` placeholder o named param), NO string concat
- [ ] NoSQL: input sanitized prima di query Mongo/Redis
- [ ] OS command: NO `Runtime.exec(userInput)` / `subprocess.run(shell=True, ...)`
- [ ] HTML output sanitized (Angular default OK, server-side jsoup/DOMPurify)
- [ ] CSV export: escape leading `=` `+` `-` `@` (formula injection)

### A04: Insecure Design

- [ ] Rate limiting su endpoint sensibili (login, password reset, AI)
- [ ] CSRF protection enabled (Spring Security default OK)
- [ ] Default-deny: nuovo endpoint richiede auth a meno che esplicitamente public

### A05: Security Misconfiguration

- [ ] CORS whitelist specifico (no `*`)
- [ ] Headers di sicurezza (CSP, X-Frame-Options, X-Content-Type-Options)
- [ ] Debug/swagger disabilitati in prod (`@Profile("!prod")`)
- [ ] Error response generico in prod (no stack trace leak)

### A06: Vulnerable and Outdated Components

- [ ] Nuova dipendenza è LEGIT (verifica npmjs.com / pypi.org / maven central)
- [ ] Versione pinned (`^11.4.2`, non `latest`)
- [ ] `npm audit` / `mvn dependency-check` / `safety check` puliti
- [ ] No package "slopsquatted" (typo di nome popolare)

### A07: Identification and Authentication Failures

- [ ] Lockout policy dopo N login falliti
- [ ] Password reset token con scadenza < 1h
- [ ] Session timeout configurato
- [ ] MFA opt-in dove possibile

### A08: Software and Data Integrity Failures

- [ ] Deserializer sicuro (no Java native serialization su input user)
- [ ] Webhook signature verified (HMAC)
- [ ] Deploy artifact integrity verified (checksum)

### A09: Security Logging and Monitoring Failures

- [ ] Auth events loggati (login success/fail, password reset)
- [ ] Log NON contiene PII completo (mask email, full token)
- [ ] Alert configurato su pattern sospetti (5xx burst, login bruteforce)

### A10: Server-Side Request Forgery (SSRF)

- [ ] URL fetch user-supplied → allowlist domain
- [ ] No request a `localhost` / private IP da input user
- [ ] Timeout su outbound HTTP

## Check rapidi (grep)

```bash
# Hardcoded secret
grep -rE "(API_KEY|password|secret|token)\s*=\s*['\"]" src/ --include="*.{java,ts,py}"

# SQL injection candidate
grep -rE "String\s+\+\s+.*(SELECT|WHERE|FROM)" src/ --include="*.java"

# Eval pattern
grep -rnE "eval\(|exec\(|Runtime\.exec" src/

# Wildcard CORS
grep -rE "Access-Control-Allow-Origin.*\*" .
```

## Anti-pattern

- ❌ Sanitize output but trust input (defense-in-depth requires both)
- ❌ "Internal endpoint, no auth needed" (assume hostile network always)
- ❌ Log full request body (PII risk)
- ❌ Custom crypto (use jose, libsodium, Spring Security)

## Refs

- [OWASP Top 10 2021](https://owasp.org/Top10/)
- [Spring Security reference](https://docs.spring.io/spring-security/reference/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
