# OpenSpec Skill: Security Rules & Compliance

**Type:** Security & Compliance  
**Scope:** Reusable across all OpenSpec projects  
**Version:** 1.0  
**Status:** Active

---

## 1. Purpose

Establish crisp, enforceable security rules that:
- Prevent committed secrets and credentials
- Protect private family media from public exposure
- Enforce secure coding practices
- Integrate security into the development workflow
- Support automated compliance checking

---

## 2. Core Security Rules

### Rule 1: Never Commit Secrets
**Severity:** CRITICAL  
**Automation:** Pre-commit hook + CI check

```bash
# ❌ FORBIDDEN
AWS_SECRET_KEY=abc123xyz
DATABASE_PASSWORD=secret
STRIPE_API_KEY=sk_live_...
```

```bash
# ✅ CORRECT
# Use .env.example with placeholders
AWS_SECRET_KEY=YOUR_AWS_SECRET_KEY_HERE
DATABASE_PASSWORD=YOUR_DB_PASSWORD_HERE
STRIPE_API_KEY=sk_live_YOUR_KEY_HERE

# Load from environment at runtime
const apiKey = process.env.STRIPE_API_KEY;
```

**Enforcement:**
- `.env` files in `.gitignore` (always)
- CI check: `git-secrets` or similar to scan for patterns
- Code review: Manual check for hardcoded credentials
- Pre-commit hook: Reject `.env` file commits

**Tool:** Use `detect-secrets` or `git-secrets`
```bash
# Install
npm install --save-dev detect-secrets

# CI check
detect-secrets scan --baseline .secrets.baseline
```

---

### Rule 2: Never Commit Private Media
**Severity:** CRITICAL  
**Automation:** Pre-commit hook + CI check

```bash
# ❌ FORBIDDEN
public/media/family-vacation-2026.jpg
src/assets/family-photo.png
docs/images/grandma-birthday.mp4
```

```bash
# ✅ CORRECT
# Private media stored separately (not committed)
media-private/family-vacation-2026.jpg  # .gitignore
public/media/                           # .gitignore (PUBLIC only)

# Reference in code (URI loaded at runtime)
<img src={`/media/${mediaId}.jpg`} />
```

**Enforcement:**
- `media-private/` directory in `.gitignore`
- `public/media/` in `.gitignore` (not committed; uploaded separately)
- CI check: Scan for image/video file extensions in src/
- Code review: Verify all media is referenced, not embedded

**Tool:** Gitignore enforcement + file extension check
```bash
# CI: Check for forbidden media files
find . -name "*.jpg" -o -name "*.png" -o -name "*.mp4" | \
  grep -v node_modules | \
  grep -v public/media | \
  grep -v media-private | \
  xargs -r echo "ERROR: Found committed media files"
```

---

### Rule 3: Mark Synthetic Data & Test Fixtures
**Severity:** HIGH  
**Automation:** Linter + comment validation

```typescript
// ❌ DANGEROUS: Real family data looks like test data
const trip = {
  title: "Texas 2026",
  startDate: "2026-01-15"
};

// ✅ CORRECT: Explicitly marked as synthetic
/* SYNTHETIC FIXTURE — Do not use real family data in this file */
const trip = {
  title: "Texas 2026",  // SYNTHETIC: Example trip for testing
  startDate: "2026-01-15"  // SYNTHETIC
};
```

**Enforcement:**
- Comment requirement: Mark synthetic data with `// SYNTHETIC FIXTURE`
- Linter rule: Flag any test/fixture files without marker
- Code review: Verify all fixture comments present
- CI: Automated check for `SYNTHETIC` marker in test files

**Tool:** ESLint custom rule
```json
{
  "rules": {
    "no-unmarked-fixtures": "error",
    "no-hardcoded-credentials": "error",
    "no-sensitive-data-in-comments": "warn"
  }
}
```

---

### Rule 4: Type-Safe Credential Handling
**Severity:** HIGH  
**Automation:** TypeScript strict mode + linter

```typescript
// ❌ DANGEROUS: Type-unsafe, allows wrong values
const apiKey = process.env.API_KEY;  // could be undefined
const password = process.env.PASSWORD;  // any string accepted

// ✅ CORRECT: Type-safe, requires explicit handling
type Secret = string & { readonly __brand: "Secret" };

function brandSecret(value: string): Secret {
  if (!value) throw new Error("Secret cannot be empty");
  return value as Secret;
}

const apiKey: Secret = brandSecret(process.env.API_KEY || "");
const password: Secret = brandSecret(process.env.PASSWORD || "");

// TypeScript prevents passing Secret where string expected
function sendRequest(url: string, auth: Secret) {
  // Safe to use auth in sensitive context
}
```

**Enforcement:**
- TypeScript strict mode: `strict: true`
- No implicit `any` for environment variables
- Linter rule: Flag missing null checks
- Code review: Verify type safety

---

### Rule 5: Secure Content Validation
**Severity:** HIGH  
**Automation:** Build-time schema validation

```typescript
// ❌ DANGEROUS: No validation, could contain sensitive data
const trip = JSON.parse(tripJson);

// ✅ CORRECT: Runtime schema validation
import { z } from "zod";

const tripSchema = z.object({
  id: z.string().min(1),
  title: z.string().min(1),
  startDate: z.string().date(),
  endDate: z.string().date(),
  // Explicit whitelist of fields
  // No arbitrary data allowed
});

const trip = tripSchema.parse(tripJson);
```

**Enforcement:**
- Zod or similar for content validation
- Fail build if validation fails
- Allowlist (not blocklist) for fields
- CI: `npm run validate` before build

---

### Rule 6: Environment Isolation
**Severity:** HIGH  
**Automation:** Build-time config check + runtime assertion

```typescript
// ❌ DANGEROUS: No environment awareness
const API_URL = "https://api.example.com";
const DATABASE_URL = "prod-db.example.com";

// ✅ CORRECT: Environment-aware configuration
const ENV = process.env.NODE_ENV || "development";

const config = {
  development: {
    API_URL: "http://localhost:3000",
    DATABASE_URL: "localhost:5432",
  },
  production: {
    API_URL: process.env.PROD_API_URL,
    DATABASE_URL: process.env.PROD_DATABASE_URL,
  },
};

if (!config[ENV]) {
  throw new Error(`Unknown environment: ${ENV}`);
}

export const { API_URL, DATABASE_URL } = config[ENV];
```

**Enforcement:**
- Distinct `.env.development`, `.env.production`
- Build fails if production secrets missing in CI
- Runtime assertion: Verify correct environment loaded
- Code review: Check environment handling

---

### Rule 7: Access Control & Code Ownership
**Severity:** MEDIUM  
**Automation:** GitHub CODEOWNERS + Branch protection

```
# .github/CODEOWNERS

# Security-related files require review
*.env.* @security-team
deploy/ci/ @devops-team
openspec/security-rules/ @security-team
media-private/ @media-managers

# Sensitive content files
src/content/trips/ @family-admins
docs/ @docs-team

# General code review
src/ @engineering-team
test/ @testing-team
```

**Enforcement:**
- CODEOWNERS file defines required reviewers
- Branch protection: Require PR review before merge
- Sensitive branches: Require security review
- CI: Block merge if code ownership violated

---

### Rule 8: Audit Logging & Transparency
**Severity:** MEDIUM  
**Automation:** Git log inspection + CI audit

```bash
# ✅ CORRECT: Clear commit history
git log --oneline -5
# a1b2c3d fix: validate trip metadata before processing
# d4e5f6g feat: add synthetic Texas 2026 fixture
# h7i8j9k docs: add security review guidelines
```

**Enforcement:**
- Meaningful commit messages (not "fix" or "update")
- Linked to GitHub issues/PRs
- Audit log: Who changed what, when, why
- CI: Reject low-quality commit messages

**Tool:** commitlint
```json
{
  "extends": ["@commitlint/config-conventional"],
  "rules": {
    "subject-empty": [2, "never"],
    "subject-full-stop": [2, "never"],
    "type-enum": [2, "always", ["feat", "fix", "docs", "test", "refactor"]]
  }
}
```

---

### Rule 9: Dependency Security
**Severity:** HIGH  
**Automation:** CI scan + periodic audit

```bash
# ❌ DANGEROUS: Old/vulnerable dependencies
npm install old-package@1.0.0  # Known CVE

# ✅ CORRECT: Latest, audited dependencies
npm install package@^latest

# CI: Automatic dependency checks
npm audit
npm audit fix
```

**Enforcement:**
- `npm audit` before commit
- CI: Fail on high/critical vulnerabilities
- Automated PRs: Dependabot for updates
- Policy: Update dependencies monthly

**Tool:** npm audit + Dependabot
```bash
# Local check
npm audit

# CI check
npm ci
npm audit --audit-level=moderate
```

---

### Rule 10: Secrets Rotation Policy
**Severity:** CRITICAL  
**Automation:** Calendar reminder + CI check

**Policy:**
- Rotate all secrets every 90 days
- Rotate immediately if compromised
- Document rotation in CHANGELOG
- Maintain secret history (encrypted backup)

**Enforcement:**
- Calendar reminder: 30 days before expiry
- CI check: Flag old secrets (>90 days)
- Procedure: Rotate, test, verify, document

---

## 3. Security Checklist

### Pre-Commit (Local)
- [ ] No `.env` files staged for commit
- [ ] No hardcoded credentials or API keys
- [ ] No private media files (`.jpg`, `.mp4`, etc.)
- [ ] `git-secrets` or `detect-secrets` passes
- [ ] Commit message is clear and meaningful
- [ ] Code review: Self-review for sensitive data

### Pre-Push
- [ ] All local tests pass
- [ ] `npm audit` passes (no high/critical CVEs)
- [ ] TypeScript strict mode passes
- [ ] ESLint linter passes
- [ ] Schema validation passes (npm run validate)

### Pull Request Review
- [ ] No new secrets introduced
- [ ] No new hardcoded credentials
- [ ] Environment handling is correct
- [ ] Type safety is maintained
- [ ] Sensitive files have CODEOWNERS
- [ ] Commit history is clean

### CI/CD Pipeline
- [ ] `git-secrets` scan passes
- [ ] Media file scan passes
- [ ] Dependency audit passes
- [ ] TypeScript strict mode passes
- [ ] ESLint passes
- [ ] Schema validation passes
- [ ] All tests pass
- [ ] Build succeeds

### Deployment
- [ ] Environment variables set correctly
- [ ] Database migrations safe
- [ ] Secrets rotated if needed
- [ ] Rollback procedure documented
- [ ] Deployment logged & audited

---

## 4. Implementation Checklist

- [ ] Add `.env.example` with all required variables
- [ ] Update `.gitignore` to include `media-private/` and `public/media/`
- [ ] Install and configure `git-secrets` or `detect-secrets`
- [ ] Add ESLint rules for credential/fixture detection
- [ ] Create `.github/CODEOWNERS` file
- [ ] Add branch protection rules
- [ ] Set up Dependabot for dependency updates
- [ ] Add security checklist to PR template
- [ ] Document security procedures in QUICKSTART.md
- [ ] Add pre-commit hook script
- [ ] Test all security checks locally
- [ ] Configure CI pipeline with security jobs
- [ ] Commit security rules as openspec skill
- [ ] Create PR for security review

---

## 5. Tools & Commands

### Detect Secrets
```bash
# Install
npm install --save-dev detect-secrets

# Initial scan
detect-secrets scan --baseline .secrets.baseline

# CI check
detect-secrets scan --baseline .secrets.baseline

# Add known non-secret patterns
detect-secrets scan --baseline .secrets.baseline \
  --exclude-lines "SYNTHETIC|FIXTURE"
```

### Git Secrets
```bash
# Install
brew install git-secrets  # macOS
# or npm install --save-dev git-secrets

# Install hooks
git secrets --install

# Scan for secrets
git secrets --scan

# Add custom patterns
git secrets --add 'AWS_SECRET_KEY='
```

### Pre-Commit Hook
```bash
# .git/hooks/pre-commit
#!/bin/bash
set -e

echo "🔒 Running security checks..."

# Check for secrets
npm run security:check

# Check for private media
find . -name "*.jpg" -o -name "*.png" | \
  grep -v node_modules | \
  grep -v public/media | \
  grep -v media-private && \
  echo "❌ ERROR: Found committed media files" && \
  exit 1

# ESLint
npm run lint

# TypeScript
npm run typecheck

echo "✅ Security checks passed"
```

---

## 6. Benefits

✅ **Prevention** — Stops secrets before commit  
✅ **Automation** — No manual checks needed  
✅ **Compliance** — Meets security best practices  
✅ **Transparency** — Audit trail of all changes  
✅ **Privacy** — Protects family data  
✅ **Trust** — Build with security-first approach  
✅ **Scalability** — Works for large teams  

---

## 7. References

- [OpenSpec Framework](./../../README.md)
- [Engineering Guardrails](./../../specs/engineering-guardrails/spec.md)
- [Repository Structure Skill](./repo-structure.md)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Top 25](https://cwe.mitre.org/top25/)

---

## 8. Emergency Contacts

**If you suspect a security breach:**
1. Stop work immediately
2. Notify security team: `@security-team`
3. Create private GitHub issue (security advisory)
4. Rotate affected secrets
5. Scan commit history for exposure
6. Document incident & remediation

---

**Last Updated:** 2026-12-01  
**Author:** OpenSpec Governance  
**Status:** Active, Reusable Across All Projects

---

## Appendix: Pre-Commit Hook Template

Create `.git/hooks/pre-commit`:

```bash
#!/bin/bash
set -e

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo -e "${YELLOW}🔒 Running security checks...${NC}"

# Check for staged .env files
if git diff --cached --name-only | grep -E '\.env'; then
  echo -e "${RED}❌ ERROR: .env file staged for commit${NC}"
  exit 1
fi

# Check for private media
if git diff --cached --name-only | grep -E '\.(jpg|jpeg|png|gif|mp4|mov)$'; then
  echo -e "${RED}❌ ERROR: Media file staged for commit${NC}"
  exit 1
fi

# ESLint
if ! npm run lint > /dev/null 2>&1; then
  echo -e "${RED}❌ ESLint failed${NC}"
  exit 1
fi

# TypeScript
if ! npm run typecheck > /dev/null 2>&1; then
  echo -e "${RED}❌ TypeScript check failed${NC}"
  exit 1
fi

# Schema validation
if ! npm run validate > /dev/null 2>&1; then
  echo -e "${RED}❌ Schema validation failed${NC}"
  exit 1
fi

echo -e "${GREEN}✅ Security checks passed${NC}"
exit 0
```

Install:
```bash
chmod +x .git/hooks/pre-commit
```
