# How to Reuse OpenSpec Skills

**Skills Available:** 2 reusable skills ready for immediate use  
**Date:** 2026-12-01

---

## Quick Links

1. **Repository Structure Skill:** `openspec/skills/repo-structure.md`
   - Standardized folder layout across all projects
   - 20+ folder types defined with responsibilities
   - Gitignore templates & configuration strategy

2. **Security Rules Skill:** `openspec/skills/security-rules.md`
   - 10 core security rules (secrets, media, credentials, etc.)
   - Automation tools & pre-commit hooks
   - CI/CD integration & security checklist

3. **Change Specification:** `openspec/changes/feat-reorganize-folder-structure/`
   - Proposal, Design, Tasks for implementing reorganization
   - Ready to adapt for other projects

---

## Applying to ai-dev-guardrails

### Step 1: Copy the Skills

```bash
# From vsy-journal
cp openspec/skills/repo-structure.md /path/to/ai-dev-guardrails/openspec/skills/
cp openspec/skills/security-rules.md /path/to/ai-dev-guardrails/openspec/skills/
```

### Step 2: Create Change Specification

```bash
mkdir -p /path/to/ai-dev-guardrails/openspec/changes/feat-reorganize-folder-structure/

# Copy and adapt templates
cp openspec/changes/feat-reorganize-folder-structure/proposal.md \
   /path/to/ai-dev-guardrails/openspec/changes/feat-reorganize-folder-structure/

cp openspec/changes/feat-reorganize-folder-structure/design.md \
   /path/to/ai-dev-guardrails/openspec/changes/feat-reorganize-folder-structure/

cp openspec/changes/feat-reorganize-folder-structure/tasks.md \
   /path/to/ai-dev-guardrails/openspec/changes/feat-reorganize-folder-structure/
```

### Step 3: Adapt for Python/JS Context

**Update design.md to reflect:**
- Python-specific source structure (not Astro)
- Different build tools (pytest instead of Jest, etc.)
- Python virtualenv location
- Alternative config files (setup.py, pyproject.toml, etc.)

**Example:** Instead of src/components/, use src/modules/ or src/services/

### Step 4: Execute Tasks

Follow the 8 phases in tasks.md, adapting as needed for Python/JS

### Step 5: Validate & Merge

- All tests pass
- Linter passes
- Build succeeds
- Ready for PR review

---

## For New Projects

### Starting Fresh

1. **Bootstrap project** (Astro, Next.js, Flask, etc.)
2. **Copy skills** to openspec/skills/
3. **Create change specification** using templates
4. **Apply folder structure** from day 1
5. **No migration needed** — built in correctly from start

### Template Structure

```
new-project/
├── src/                  # Defined in repo-structure skill
├── skills/              # Defined in repo-structure skill
├── build/              # Defined in repo-structure skill
├── deploy/             # Defined in repo-structure skill
├── docs/               # Defined in repo-structure skill
├── test/               # Defined in repo-structure skill
├── scripts/            # Defined in repo-structure skill
└── openspec/           # Defined in repo-structure skill
    ├── skills/
    │   ├── repo-structure.md
    │   └── security-rules.md
    └── changes/
        └── feat-organize-structure/
            ├── proposal.md
            ├── design.md
            └── tasks.md
```

---

## Customization Examples

### For Python Projects (ai-dev-guardrails)

**Folder Structure Adaptations:**
```
src/
├── modules/            # Python modules instead of components
├── config/            # Configuration management
├── schemas/           # Pydantic/dataclass schemas instead of Zod
└── services/          # Service layer

test/
├── unit/
├── integration/
├── e2e/              # Selenium, Playwright E2E tests
└── fixtures/         # pytest fixtures

build/
├── config/
│   ├── setup.py
│   ├── pyproject.toml
│   ├── pytest.ini
│   └── .flake8
└── scripts/
    └── build.py      # Python build scripts
```

**Security Rules Adaptations:**
- Use `bandit` for Python security scanning (instead of detect-secrets)
- Use `pip-audit` for dependency vulnerability checking
- Pre-commit hook remains similar (but runs Python tools)

---

### For Node.js Projects

**Folder Structure Adaptations:**
```
src/
├── components/        # React/Vue components
├── services/          # Service layer
├── hooks/             # Custom hooks
└── types/             # TypeScript types

test/
├── unit/
├── integration/
├── e2e/              # Playwright/Cypress tests
└── fixtures/

build/
├── config/
│   ├── webpack.config.js
│   ├── tsconfig.json
│   ├── jest.config.js
│   └── .eslintrc.json
└── scripts/
    └── build.js
```

---

## Security Rules Application

### Common Across All Projects

**Always Apply:**
- Rule 1: Never commit secrets
- Rule 2: Never commit private media
- Rule 3: Mark synthetic data & fixtures
- Rule 7: Access control & code ownership
- Rule 8: Audit logging & transparency
- Rule 10: Secrets rotation policy

### Language-Specific Adjustments

**Rule 4: Type-safe credential handling**
- JavaScript/TypeScript: Use branded types as shown
- Python: Use Pydantic SecretStr or similar
- General: Use environment variables + type checking

**Rule 9: Dependency security**
- JavaScript: `npm audit`, Dependabot
- Python: `pip-audit`, safety, Dependabot
- General: Keep dependencies updated monthly

---

## Pre-Commit Hook Template (Universal)

This template works for all projects; just update tool names:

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

# JavaScript/TypeScript
if [ -f "package.json" ]; then
  npm run lint --silent || { echo -e "${RED}❌ Lint failed${NC}"; exit 1; }
  npm run typecheck --silent || { echo -e "${RED}❌ Typecheck failed${NC}"; exit 1; }
fi

# Python
if [ -f "setup.py" ] || [ -f "pyproject.toml" ]; then
  python -m pylint src/ || { echo -e "${RED}❌ Pylint failed${NC}"; exit 1; }
fi

echo -e "${GREEN}✅ Security checks passed${NC}"
```

**Install in any project:**
```bash
chmod +x .git/hooks/pre-commit
```

---

## Checklist for Reusing Skills

- [ ] Copy `openspec/skills/repo-structure.md`
- [ ] Copy `openspec/skills/security-rules.md`
- [ ] Read skills carefully & understand standards
- [ ] Copy change specification templates (proposal.md, design.md, tasks.md)
- [ ] Adapt design & tasks for your project context
- [ ] Create feature branch for reorganization
- [ ] Execute tasks in phases (1-8)
- [ ] Validate all checks pass
- [ ] Submit PR for review
- [ ] Merge when approved
- [ ] Document any project-specific adaptations

---

## Common Adaptations by Language

| Aspect | JavaScript/TypeScript | Python | Go | Rust |
|--------|----------------------|--------|-----|------|
| **Config** | tsconfig.json, jest.config.js | pyproject.toml, pytest.ini | go.mod | Cargo.toml |
| **Linter** | ESLint | pylint, flake8 | golangci-lint | clippy |
| **Formatter** | Prettier | black | gofmt | rustfmt |
| **Test Framework** | Jest, Vitest | pytest, unittest | testing | cargo test |
| **Security Scan** | npm audit | pip-audit, bandit | gosec | cargo audit |
| **Source Folder** | src/ | src/ | . (or cmd/,internal/) | src/ |

---

## Troubleshooting

### "Skills don't apply to my project"
→ Read the **Customization Examples** section above for language-specific guidance

### "Security rules conflict with my project"
→ The 10 rules are core best practices; adapt tooling (Rule 9) but keep principles (Rules 1, 2, 3)

### "Folder structure doesn't match my framework"
→ Use the **Core Principles** from repo-structure.md but adapt names; keep separation of concerns

### "Tasks take longer than estimated"
→ This is normal! Times are estimates; document actual effort for future improvements

---

## Support & Questions

**For questions on these skills:**
1. Read the skill documentation (repo-structure.md, security-rules.md)
2. Check the **Customization Examples** section above
3. Review the change specification (proposal.md, design.md, tasks.md)
4. Create an issue in your repository

**To improve these skills:**
1. Document lessons learned in your implementation
2. Create a GitHub issue with improvements
3. Submit a PR to this repository with enhancements

---

## References

- **Skill 1:** `openspec/skills/repo-structure.md`
- **Skill 2:** `openspec/skills/security-rules.md`
- **Change Spec:** `openspec/changes/feat-reorganize-folder-structure/`
- **OpenSpec Framework:** `openspec/README.md`

---

**Version:** 1.0  
**Status:** ACTIVE  
**Last Updated:** 2026-12-01
