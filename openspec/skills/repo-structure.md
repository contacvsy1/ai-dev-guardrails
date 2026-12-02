# OpenSpec Skill: Repository Structure & Organization

**Type:** Organization & Architecture  
**Scope:** Reusable across all OpenSpec projects  
**Version:** 1.0  
**Status:** Active

---

## 1. Purpose

Establish a consistent, logical folder structure across all repositories that:
- Separates concerns (source, infrastructure, documentation, testing)
- Enables code reuse and skill application
- Facilitates onboarding and navigation
- Supports automated tooling (CI/CD, linting, deployment)
- Aligns with engineering guardrails and security policies

---

## 2. Standard Folder Structure

```
<repo-root>/
├── src/                           # Application source code
│   ├── components/                # Reusable UI/feature components
│   ├── content/                   # Content schema & fixtures (Astro collections)
│   ├── layouts/                   # Page layout templates
│   ├── pages/                     # Route definitions & page templates
│   ├── styles/                    # Global styles & theme config
│   ├── utils/                     # Utility functions & helpers
│   └── types/                     # TypeScript type definitions
├── skills/                        # OpenSpec reusable skills & patterns
│   ├── repo-structure/            # This skill
│   ├── security-rules/            # Security policy enforcement
│   ├── build-pipeline/            # Build & CI/CD patterns
│   ├── content-validation/        # Schema validation patterns
│   └── deployment/                # Deployment & hosting patterns
├── build/                         # Build configuration & scripts
│   ├── config/                    # Framework config (astro, webpack, etc.)
│   ├── scripts/                   # Build automation scripts
│   ├── plugins/                   # Custom build plugins
│   └── dev-tools/                 # Development tool configuration
├── deploy/                        # Deployment infrastructure
│   ├── ci/                        # CI/CD pipeline definitions
│   ├── cd/                        # CD infrastructure & rollout configs
│   ├── docker/                    # Container definitions
│   ├── terraform/                 # IaC (optional)
│   └── env/                       # Environment configurations
├── docs/                          # Documentation
│   ├── architecture/              # System design & diagrams
│   ├── api/                       # API documentation
│   ├── guides/                    # User & contributor guides
│   ├── decisions/                 # ADR (Architecture Decision Records)
│   └── images/                    # Documentation images & diagrams
├── test/                          # Testing infrastructure
│   ├── unit/                      # Unit tests
│   ├── integration/               # Integration tests
│   ├── e2e/                       # End-to-end tests
│   ├── evals/                     # Evaluation & benchmarking tests
│   ├── fixtures/                  # Test data & mocks
│   └── coverage/                  # Coverage reports & thresholds
├── templates/                     # OpenSpec templates
│   ├── change-proposal.md
│   ├── design.md
│   ├── deployment-plan.md
│   └── tasks.md
├── openspec/                      # OpenSpec artifacts
│   ├── README.md                  # OpenSpec overview
│   ├── specs/                     # Specifications
│   ├── skills/                    # Reusable skills
│   ├── changes/                   # Change specifications
│   ├── decisions/                 # OpenSpec ADRs
│   └── artifacts/                 # OpenSpec artifacts (reports, logs)
├── scripts/                       # Repository-level scripts
│   ├── validate.ts                # Content validation
│   ├── openspec.sh                # OpenSpec CLI helpers
│   ├── import-guardrails.sh       # Guardrails enforcement
│   ├── setup.sh                   # Environment setup
│   ├── ci.sh                      # CI orchestration
│   └── deploy.sh                  # Deployment helpers
├── public/                        # Static assets (served as-is)
│   └── media/                     # Public media (images, videos, etc.)
├── media-private/                 # Private media (NOT committed)
│   └── .gitkeep
├── .github/                       # GitHub-specific config
│   ├── workflows/                 # GitHub Actions
│   ├── CODEOWNERS                 # Code ownership
│   └── ISSUE_TEMPLATE/            # Issue templates
├── config/                        # Configuration files
│   ├── .eslintrc.json
│   ├── .prettierrc.json
│   ├── jest.config.json
│   ├── tsconfig.json
│   └── astro.config.mjs
├── .gitignore                     # Git ignore rules
├── .env.example                   # Example environment variables
├── package.json                   # Dependencies & npm scripts
├── package-lock.json              # Locked dependencies
├── README.md                      # Project overview
├── QUICKSTART.md                  # Developer quick start
├── REVIEW.md                      # Review guidelines
└── CHANGELOG.md                   # Release notes
```

---

## 3. Folder Responsibilities

### `src/` — Application Source Code
**Purpose:** All executable application code
- **components/** — Reusable UI components
- **content/** — Content collections & schemas
- **layouts/** — Page layout templates
- **pages/** — Route definitions
- **styles/** — Global styles & theme
- **utils/** — Utility functions
- **types/** — TypeScript type definitions

**Rules:**
- No test files in src/ (use `/test/`)
- No scripts in src/ (use `/scripts/` or `/build/scripts/`)
- No build config in src/ (use `/build/config/`)

---

### `skills/` — OpenSpec Reusable Skills
**Purpose:** Reusable architectural patterns & automation
- **repo-structure/** — Folder organization standards
- **security-rules/** — Security policy enforcement
- **build-pipeline/** — CI/CD patterns
- **content-validation/** — Schema validation patterns
- **deployment/** — Infrastructure patterns

**Format:** Each skill is a directory containing:
- `index.md` or `SKILL.md` — Skill definition
- `rules.md` — Enforcement rules
- `examples/` — Example implementations
- `checklist.md` — Implementation checklist

---

### `build/` — Build Configuration & Scripts
**Purpose:** Framework, build tool, and development config
- **config/** — Framework configuration (astro.config.mjs, tsconfig.json, etc.)
- **scripts/** — Build automation (validate.ts, generate.ts, etc.)
- **plugins/** — Custom build plugins
- **dev-tools/** — Development tool configuration

---

### `deploy/` — Deployment Infrastructure
**Purpose:** CI/CD, deployment automation, infrastructure config
- **ci/** — GitHub Actions workflows
- **cd/** — Deployment scripts
- **docker/** — Container definitions
- **terraform/** — Infrastructure as Code
- **env/** — Environment configurations

**Rules:**
- Never commit secrets (.env files must use .env.example)
- All scripts must be idempotent
- Infrastructure must be version-controlled

---

### `docs/` — Documentation
**Purpose:** All project documentation
- **architecture/** — System design & diagrams
- **api/** — API reference
- **guides/** — User & contributor guides
- **decisions/** — Architecture Decision Records
- **images/** — Documentation assets

---

### `test/` — Testing Infrastructure
**Purpose:** All test code, fixtures, and evaluation
- **unit/** — Unit tests
- **integration/** — Integration tests
- **e2e/** — End-to-end tests
- **evals/** — Evaluation & benchmarking tests
- **fixtures/** — Test data & mock objects
- **coverage/** — Coverage reports

**Rules:**
- Mirror src/ structure for navigation
- Coverage minimum: 70%
- Synthetic test data must be marked as fixtures

---

## 4. Configuration Files Location

**Option A: `/config/` directory (recommended)**
```
config/
├── .eslintrc.json
├── .prettierrc.json
├── jest.config.json
├── tsconfig.json
├── astro.config.mjs
└── .env.example
```

**Option B: Root directory (framework defaults)**
- Keep framework defaults at root if required
- Document in README
- Ensure tools use consistent configuration

---

## 5. Gitignore Strategy

```gitignore
# Dependencies
node_modules/
.pnp
.pnp.js

# Build output
dist/
build/
.astro/

# Testing
coverage/
*.lcov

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

# Private media (NEVER commit)
media-private/
public/media/

# OS
.DS_Store
Thumbs.db

# System
.cache/
.tmp/
temp/
```

---

## 6. Implementation Checklist

- [ ] Create folder structure as defined
- [ ] Move existing files to appropriate folders
- [ ] Update all import paths in source
- [ ] Update script references in package.json
- [ ] Update CI/CD workflows
- [ ] Update README.md with folder structure
- [ ] Update QUICKSTART.md with navigation
- [ ] Add openspec/skills/ documentation
- [ ] Test build process
- [ ] Run all checks (lint, typecheck, test)
- [ ] Commit as formal openspec change
- [ ] Create PR for review

---

## 7. Benefits

✅ Consistency — All projects follow same structure  
✅ Discoverability — Easy to find code, tests, docs  
✅ Automation — Tooling can rely on consistent paths  
✅ Onboarding — New developers learn pattern once  
✅ Scalability — Structure supports growth  
✅ Compliance — Security integrated by design  
✅ Maintenance — Easier to refactor & upgrade  

---

## 8. References

- [OpenSpec Framework](./../../README.md)
- [Engineering Guardrails](./../../specs/engineering-guardrails/spec.md)
- [Security Rules Skill](./security-rules/index.md)

---

**Last Updated:** 2026-12-01  
**Author:** OpenSpec Governance  
**Status:** Active, Reusable Across All Projects
