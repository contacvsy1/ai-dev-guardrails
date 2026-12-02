# Design Specification: Repository Structure Reorganization

**Change ID:** `feat/reorganize-folder-structure`  
**Date:** 2026-12-01  
**Status:** DESIGN

---

## 1. Architecture Overview

### Current Structure Issues
```
vsy-journal/
├── astro.config.mjs             ❌ Config at root
├── tsconfig.json                ❌ Config at root
├── jest.config.json             ❌ Config at root
├── .eslintrc.json               ❌ Config at root
├── .prettierrc.json             ❌ Config at root
├── QUICKSTART.md                ❌ Doc at root
├── REVIEW.md                    ❌ Doc at root
├── MILESTONE_1_REPORT.md        ❌ Doc at root
├── scripts/
│   ├── validate.ts              ✓ Script in scripts/
│   ├── openspec.sh
│   └── import-guardrails.sh
├── docs/                        ✓ Docs folder exists
├── templates/                   ✓ Templates exist
├── openspec/                    ✓ OpenSpec artifacts
├── src/                         ✓ Source at src/
├── tests/                       ✓ Tests exist (but named "tests" not "test")
└── ...
```

**Problems:**
1. Configuration files scattered at root (5 files)
2. Documentation scattered at root (3 files)
3. Test folder named "tests" not "test"
4. No centralized `build/`, `deploy/` folders
5. No logical `skills/` folder for reusable patterns
6. No clear separation of concerns

---

## 2. Proposed Architecture

### Target Structure

```
vsy-journal/
├── src/                              # Application source code
│   ├── components/
│   │   ├── Hero.astro
│   │   ├── DayNav.astro
│   │   ├── DaySection.astro
│   │   ├── EventCard.astro
│   │   ├── Gallery.astro
│   │   ├── Lightbox.astro
│   │   ├── Video.astro
│   │   ├── FactBox.astro
│   │   └── TripMap.astro
│   ├── content/
│   │   ├── config.ts
│   │   └── trips/texas-2026/
│   │       ├── index.yml
│   │       └── day-1.md
│   ├── layouts/
│   │   ├── TripLayout.astro
│   │   └── DayLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   └── trips/[slug]/
│   │       └── index.astro
│   ├── styles/
│   │   ├── global.css
│   │   └── components.css
│   ├── utils/
│   └── types/
├── skills/                          # OpenSpec reusable skills
│   ├── repo-structure.md            # Repository organization skill
│   └── security-rules.md            # Security policy skill
├── build/                           # Build configuration & scripts
│   ├── config/
│   │   ├── astro.config.mjs
│   │   ├── tsconfig.json
│   │   ├── jest.config.json
│   │   ├── .eslintrc.json
│   │   └── .prettierrc.json
│   └── scripts/
│       └── (custom build scripts if needed)
├── deploy/                          # Deployment infrastructure
│   ├── ci/
│   │   └── (CI configuration - .github/workflows/ native)
│   └── env/
│       ├── .env.example
│       ├── .env.development
│       └── .env.production
├── docs/                            # Documentation (expanded)
│   ├── architecture/
│   │   └── folder-structure.md
│   ├── guides/
│   │   ├── QUICKSTART.md
│   │   ├── REVIEW.md
│   │   └── CONTRIBUTOR.md
│   ├── decisions/
│   │   └── (Architecture Decision Records)
│   └── images/
│       └── (Diagrams, screenshots)
├── test/                            # Testing (renamed from "tests")
│   ├── unit/
│   │   └── schema.test.ts
│   ├── integration/
│   ├── e2e/
│   ├── evals/
│   │   └── performance.test.ts
│   ├── fixtures/
│   │   └── synthetic-trips.json
│   └── coverage/
├── scripts/                         # Repository-level scripts
│   ├── validate.ts                  # Content validation
│   ├── openspec.sh                  # OpenSpec helpers
│   ├── import-guardrails.sh         # Guardrails enforcement
│   ├── setup.sh                     # Initial setup
│   └── deploy.sh                    # Deployment helpers
├── openspec/                        # OpenSpec governance artifacts
│   ├── README.md
│   ├── specs/
│   │   └── engineering-guardrails/
│   │       └── spec.md
│   ├── skills/
│   │   ├── repo-structure.md        # THIS SKILL
│   │   └── security-rules.md        # Security skill
│   ├── changes/
│   │   ├── milestone-1-astro-scaffold/
│   │   │   ├── proposal.md
│   │   │   ├── design.md
│   │   │   └── tasks.md
│   │   └── feat-reorganize-folder-structure/
│   │       ├── proposal.md          # This change
│   │       ├── design.md            # This document
│   │       └── tasks.md
│   ├── decisions/
│   └── artifacts/
│       └── MILESTONE_1_REPORT.md    # (moved here)
├── templates/                       # OpenSpec templates
│   ├── change-proposal.md
│   ├── design.md
│   ├── deployment-plan.md
│   └── tasks.md
├── public/                          # Static assets (served as-is)
│   ├── favicon.svg
│   ├── favicon.ico
│   └── media/                       # (empty, public media only)
├── media-private/                   # Private media (NOT committed)
│   └── .gitkeep
├── .github/
│   ├── workflows/
│   │   └── ci.yml                   # (stays in .github)
│   └── CODEOWNERS                   # (NEW - security ownership)
├── .gitignore                       # (updated)
├── .env.example                     # (NEW in deploy/env/)
├── package.json                     # (references updated)
├── package-lock.json
├── README.md                        # (updated with new structure)
└── CHANGELOG.md                     # (NEW - release notes)
```

---

## 3. File Movement Plan

### Configuration Files: Root → `build/config/`

| From | To | Note |
|------|-----|------|
| `astro.config.mjs` | `build/config/astro.config.mjs` | Link or symlink at root optional |
| `tsconfig.json` | `build/config/tsconfig.json` | Root reference if framework needs it |
| `jest.config.json` | `build/config/jest.config.json` | npm script will reference new path |
| `.eslintrc.json` | `build/config/.eslintrc.json` | ESLint looks for in root or config/ |
| `.prettierrc.json` | `build/config/.prettierrc.json` | Prettier looks in root or config/ |

**Decision:** Keep framework configs at root if required by Astro/Jest/ESLint; link/document in .eslintrc that they're in build/config/

### Documentation Files: Root → `docs/guides/`

| From | To |
|------|-----|
| `QUICKSTART.md` | `docs/guides/QUICKSTART.md` |
| `REVIEW.md` | `docs/guides/REVIEW.md` |
| `MILESTONE_1_REPORT.md` | `openspec/artifacts/MILESTONE_1_REPORT.md` |

### Test Files: `tests/` → `test/`

| From | To |
|------|-----|
| `tests/schema.test.ts` | `test/unit/schema.test.ts` |

---

## 4. Import Path Updates

### TypeScript/JavaScript imports
```typescript
// Before
import { validateContent } from '../scripts/validate';

// After
import { validateContent } from '../../scripts/validate';
```

### Package.json scripts
```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint . --config build/config/.eslintrc.json",
    "validate": "tsx scripts/validate.ts",
    "test": "jest --config build/config/jest.config.json",
    "build": "astro build --config build/config/astro.config.mjs",
    "preview": "astro preview"
  }
}
```

### CI/CD Workflow updates
```yaml
# .github/workflows/ci.yml
- name: Type Check
  run: npx tsc --noEmit --project build/config/tsconfig.json

- name: Lint
  run: npm run lint

- name: Build
  run: npm run build
```

---

## 5. Configuration File Strategy

### Option A: Keep at Root (Recommended for MVP)
- Astro, Jest, ESLint, Prettier expect root location
- Less friction during migration
- Link/symlink to build/config/ for reference
- Plan to move in future refactor

### Option B: Move to build/config/ (Requires tool config)
- Cleaner structure
- Tools must be configured to look in build/config/
- Potential friction with framework defaults
- More complex package.json scripts

**Decision:** Use **Option A** for this phase:
- Keep framework configs at root initially
- Document in build/config/ as reference
- Plan complete move for M2.5

---

## 6. .gitignore Updates

**Add:**
```
# Private media (NEVER commit family photos/videos)
media-private/
public/media/

# Test coverage
test/coverage/
*.lcov

# Build output
dist/
.astro/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# Environment
.env
.env.local
.env.*.local

# OS
.DS_Store
Thumbs.db

# System
.cache/
.tmp/
temp/
```

**Remove any existing patterns; add comprehensive rules**

---

## 7. CODEOWNERS Configuration

```
# .github/CODEOWNERS

# Security-related files
deploy/ci/ @devops-team
openspec/skills/security-rules.md @security-team
.github/CODEOWNERS @security-team

# Documentation
docs/ @docs-team
openspec/specs/ @architecture-team

# Content
src/content/ @family-admins
media-private/ @media-managers

# Testing
test/ @qa-team

# Source code
src/ @engineering-team
```

---

## 8. Pre-Commit Hook

Create `.git/hooks/pre-commit` with security checks:

```bash
#!/bin/bash
set -e

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

echo -e "${YELLOW}🔒 Pre-commit security checks...${NC}"

# Check for staged .env files
if git diff --cached --name-only | grep -E '\.env'; then
  echo -e "${RED}❌ ERROR: .env file staged${NC}"
  exit 1
fi

# Check for private media
if git diff --cached --name-only | grep -E '\.(jpg|jpeg|png|gif|mp4|mov)$'; then
  echo -e "${RED}❌ ERROR: Media file staged${NC}"
  exit 1
fi

# ESLint
npm run lint --silent || { echo -e "${RED}❌ ESLint failed${NC}"; exit 1; }

# TypeScript
npm run typecheck --silent || { echo -e "${RED}❌ Type check failed${NC}"; exit 1; }

echo -e "${GREEN}✅ Security checks passed${NC}"
```

**Install:**
```bash
chmod +x .git/hooks/pre-commit
```

---

## 9. Migration Process

**Step 1: Create new folder structure** (5 min)
```bash
mkdir -p build/config build/scripts deploy/ci deploy/cd deploy/env
mkdir -p docs/architecture docs/guides docs/decisions docs/images
mkdir -p test/unit test/integration test/e2e test/evals test/fixtures test/coverage
mkdir -p skills
```

**Step 2: Move files** (10 min)
```bash
# Move configs
cp astro.config.mjs build/config/
cp tsconfig.json build/config/
cp jest.config.json build/config/
cp .eslintrc.json build/config/
cp .prettierrc.json build/config/

# Move docs
mv QUICKSTART.md docs/guides/
mv REVIEW.md docs/guides/
mv MILESTONE_1_REPORT.md openspec/artifacts/

# Rename tests folder
mv tests test/unit

# Move .env.example
cp .env.example deploy/env/ || true

# Move skills
cp openspec/skills/repo-structure.md skills/
cp openspec/skills/security-rules.md skills/
```

**Step 3: Update configuration references** (5 min)
- Update package.json scripts
- Update CI/CD workflows
- Update documentation links

**Step 4: Validate** (5 min)
```bash
npm run lint
npm run typecheck
npm run validate
npm run test
npm run build
```

**Step 5: Commit** (5 min)
```bash
git add .
git commit -m "refactor: reorganize folder structure per OpenSpec skills"
git push
```

---

## 10. Rollback Plan

If migration has issues:

```bash
# Revert last commit
git reset --hard HEAD~1

# Restore original structure
# (Most files still in repo; only copy locations change)

# Revert package.json scripts
git checkout HEAD -- package.json
```

**Reversibility:** Very high - most files stay in repo; only locations change

---

## 11. Dependency on Skills

**This design depends on:**
1. `openspec/skills/repo-structure.md` ✅ Created
2. `openspec/skills/security-rules.md` ✅ Created

**These skills are reusable for:**
- ai-dev-guardrails (Python projects)
- Future vsy-journal Milestones (M2+)
- Any new OpenSpec projects

---

## 12. Success Metrics

- ✅ All files in new locations
- ✅ All imports updated
- ✅ All scripts execute from new paths
- ✅ Build passes (npm run build)
- ✅ Tests pass (npm run test)
- ✅ Linter passes (npm run lint)
- ✅ TypeScript passes (npm run typecheck)
- ✅ Validation passes (npm run validate)
- ✅ CI/CD pipeline runs successfully
- ✅ No new warnings or errors
- ✅ Documentation updated
- ✅ Ready for reuse in other projects

---

## 13. References

- [Repo Structure Skill](./../../skills/repo-structure.md)
- [Security Rules Skill](./../../skills/security-rules.md)
- [Proposal](./proposal.md)
- [Tasks](./tasks.md)

---

**Last Updated:** 2026-12-01  
**Status:** DESIGN REVIEW READY
