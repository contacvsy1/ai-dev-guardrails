# Task Breakdown: Repository Structure Reorganization

**Change ID:** `feat/reorganize-folder-structure`  
**Total Tasks:** 24  
**Estimated Effort:** 6-8 hours  
**Date Created:** 2026-12-01

---

## Overview

| Phase | Tasks | Duration | Status |
|-------|-------|----------|--------|
| Phase 1: Setup | 2 | 15 min | Pending |
| Phase 2: Skill Creation | 2 | 1 hour | ✅ Complete |
| Phase 3: Folder Structure | 4 | 30 min | Pending |
| Phase 4: File Migration | 6 | 1 hour | Pending |
| Phase 5: Import Updates | 4 | 1 hour | Pending |
| Phase 6: Configuration | 3 | 30 min | Pending |
| Phase 7: Validation | 2 | 1 hour | Pending |
| Phase 8: Documentation | 1 | 30 min | Pending |

---

## Phase 1: Setup (15 min)

### Task 1.1: Create feature branch
- [ ] Create branch: `git checkout -b feat/reorganize-folder-structure`
- [ ] Update CHANGELOG.md with feature header
- [ ] Verification: `git branch` shows feature branch active

**Deliverable:** Feature branch ready for commits

---

### Task 1.2: Create .env files
- [ ] Create `deploy/env/.env.example` with all required variables
- [ ] Create `.env.development` (or reference in QUICKSTART.md)
- [ ] Update `.gitignore` to exclude `.env` files
- [ ] Verification: `ls deploy/env/` shows example file

**Deliverable:** Environment configuration templates ready

---

## Phase 2: Skill Creation (1 hour) ✅

### Task 2.1: Create Repository Structure Skill ✅
- [x] Create `openspec/skills/repo-structure.md`
- [x] Document standard folder structure
- [x] Define responsibility matrix
- [x] Include implementation checklist
- [x] Add benefits & anti-patterns

**Deliverable:** `openspec/skills/repo-structure.md` (9.6 KB, complete)

---

### Task 2.2: Create Security Rules Skill ✅
- [x] Create `openspec/skills/security-rules.md`
- [x] Define 10 core security rules
- [x] Document automation tools
- [x] Include pre-commit hook template
- [x] Add security checklist

**Deliverable:** `openspec/skills/security-rules.md` (13.5 KB, complete)

---

## Phase 3: Folder Structure (30 min)

### Task 3.1: Create new folder hierarchy
- [ ] Create `build/config/` directory
- [ ] Create `build/scripts/` directory (if needed)
- [ ] Create `deploy/ci/` directory
- [ ] Create `deploy/cd/` directory
- [ ] Create `deploy/env/` directory
- [ ] Create `docs/architecture/` directory
- [ ] Create `docs/guides/` directory
- [ ] Create `docs/decisions/` directory
- [ ] Create `docs/images/` directory
- [ ] Create `test/unit/` directory
- [ ] Create `test/integration/` directory
- [ ] Create `test/e2e/` directory
- [ ] Create `test/evals/` directory
- [ ] Create `test/fixtures/` directory
- [ ] Create `test/coverage/` directory
- [ ] Create `skills/` directory

**Command:**
```bash
mkdir -p build/config build/scripts deploy/ci deploy/cd deploy/env
mkdir -p docs/architecture docs/guides docs/decisions docs/images
mkdir -p test/unit test/integration test/e2e test/evals test/fixtures test/coverage
mkdir -p skills
```

**Verification:**
```bash
find . -type d -name "build" -o -name "deploy" -o -name "test" | head -20
```

**Deliverable:** Complete folder hierarchy created

---

### Task 3.2: Add .gitkeep files
- [ ] Add `build/scripts/.gitkeep`
- [ ] Add `deploy/ci/.gitkeep`
- [ ] Add `deploy/cd/.gitkeep`
- [ ] Add `test/integration/.gitkeep`
- [ ] Add `test/e2e/.gitkeep`
- [ ] Add `test/evals/.gitkeep`
- [ ] Add `media-private/.gitkeep`

**Deliverable:** Empty directories preserved in git

---

### Task 3.3: Create folder README files
- [ ] Create `build/config/README.md` (explanation of configs)
- [ ] Create `deploy/README.md` (deployment guide)
- [ ] Create `docs/README.md` (documentation index)
- [ ] Create `test/README.md` (testing guide)
- [ ] Create `skills/README.md` (skills index)

**Deliverable:** Navigation guide for each major folder

---

### Task 3.4: Update root .gitignore
- [ ] Add `media-private/`
- [ ] Add `public/media/`
- [ ] Add `test/coverage/`
- [ ] Add `dist/`
- [ ] Add `.astro/`
- [ ] Add `.env` and `.env.local`
- [ ] Review and consolidate existing rules
- [ ] Verification: `git status` shows no unintended ignores

**Deliverable:** Comprehensive .gitignore in place

---

## Phase 4: File Migration (1 hour)

### Task 4.1: Move configuration files
- [ ] Copy `astro.config.mjs` → `build/config/astro.config.mjs`
- [ ] Copy `tsconfig.json` → `build/config/tsconfig.json`
- [ ] Copy `jest.config.json` → `build/config/jest.config.json`
- [ ] Copy `.eslintrc.json` → `build/config/.eslintrc.json`
- [ ] Copy `.prettierrc.json` → `build/config/.prettierrc.json`
- [ ] **Decision:** Keep root copies for framework compatibility OR create symlinks
- [ ] Update any config cross-references
- [ ] Verification: `ls build/config/` shows all 5 config files

**Deliverable:** Configuration files moved and duplicated/linked

**Decision to Make:** Keep at root for framework defaults, link to build/config/ for reference?

---

### Task 4.2: Move documentation files
- [ ] Move `QUICKSTART.md` → `docs/guides/QUICKSTART.md`
- [ ] Move `REVIEW.md` → `docs/guides/REVIEW.md`
- [ ] Move `MILESTONE_1_REPORT.md` → `openspec/artifacts/MILESTONE_1_REPORT.md`
- [ ] Update links in moved files (relative path updates)
- [ ] Create index files linking to docs
- [ ] Verification: `ls docs/guides/` shows guides

**Deliverable:** Documentation properly organized

---

### Task 4.3: Reorganize test files
- [ ] Move `tests/schema.test.ts` → `test/unit/schema.test.ts`
- [ ] Delete empty `tests/` directory (after verification)
- [ ] Update jest.config.json to reference `test/` instead of `tests/`
- [ ] Verification: `ls test/unit/` shows test files

**Deliverable:** Test files reorganized under test/ folder

---

### Task 4.4: Copy skills to openspec/skills/
- [ ] Copy `openspec/skills/repo-structure.md` (already exists)
- [ ] Copy `openspec/skills/security-rules.md` (already exists)
- [ ] Copy `openspec/skills/repo-structure.md` → `skills/repo-structure.md`
- [ ] Copy `openspec/skills/security-rules.md` → `skills/security-rules.md`
- [ ] Update cross-references in both locations
- [ ] Verification: Both openspec/ and skills/ have copies

**Deliverable:** Skills documented in both locations (OpenSpec artifact + reusable skill)

---

### Task 4.5: Move environment templates
- [ ] Create `deploy/env/.env.example` with template variables
- [ ] Create `deploy/env/.env.development` (or document in QUICKSTART.md)
- [ ] Update `.gitignore` to exclude `.env` files
- [ ] Update README with environment setup instructions
- [ ] Verification: `ls deploy/env/` shows template files

**Deliverable:** Environment configuration properly located

---

### Task 4.6: Verify file integrity
- [ ] Confirm no files lost in migration
- [ ] `git status` shows all moves/copies
- [ ] File content checksums match (optional spot-check)
- [ ] No duplicate files in multiple locations (except intended)

**Deliverable:** All files migrated safely

---

## Phase 5: Import Path Updates (1 hour)

### Task 5.1: Update TypeScript imports in src/
- [ ] Search: `grep -r "import.*from.*scripts" src/`
- [ ] Update any import paths from scripts
- [ ] Update any import paths from tests
- [ ] Run `npm run typecheck` to verify imports work
- [ ] Verification: No TypeScript errors

**Deliverable:** All source imports point to correct locations

---

### Task 5.2: Update package.json scripts
- [ ] Update `typecheck` script: `tsc --noEmit`
- [ ] Update `lint` script: ESLint configuration path if needed
- [ ] Update `validate` script: points to `scripts/validate.ts`
- [ ] Update `test` script: jest.config.json path if moved
- [ ] Update `build` script: astro.config.mjs path if moved
- [ ] Run each script to verify it executes correctly
- [ ] Verification: `npm run build` succeeds, `npm run test` passes

**Deliverable:** All npm scripts working from new paths

---

### Task 5.3: Update CI/CD workflows
- [ ] Update `.github/workflows/ci.yml` to use new config paths (if any)
- [ ] Update lint step: `npm run lint`
- [ ] Update typecheck step: `npm run typecheck`
- [ ] Update validate step: `npm run validate`
- [ ] Update test step: `npm run test`
- [ ] Update build step: `npm run build`
- [ ] Verification: Workflow syntax valid, paths correct

**Deliverable:** GitHub Actions workflow updated

---

### Task 5.4: Update documentation links
- [ ] Update `README.md` with new folder structure diagram
- [ ] Update `docs/guides/QUICKSTART.md` with navigation guide
- [ ] Update `docs/guides/REVIEW.md` with file locations
- [ ] Update all relative links in moved files
- [ ] Update openspec change specs with correct paths
- [ ] Verification: All links work, no 404s

**Deliverable:** Documentation links updated

---

## Phase 6: Configuration (30 min)

### Task 6.1: Create .github/CODEOWNERS
- [ ] Create `.github/CODEOWNERS` file
- [ ] Add security team as default reviewer: `* @security-team`
- [ ] Add specific rules for sensitive files:
  - Security files: `openspec/skills/security-rules.md`
  - Deployment files: `deploy/**`
  - Configuration: `build/config/**`
- [ ] Document in CONTRIBUTING.md or QUICKSTART.md
- [ ] Verification: GitHub recognizes CODEOWNERS

**Deliverable:** CODEOWNERS file configured

---

### Task 6.2: Create pre-commit hook
- [ ] Create `.git/hooks/pre-commit` with security checks
- [ ] Check for staged .env files
- [ ] Check for media files (jpg, png, mp4, etc.)
- [ ] Run ESLint and TypeScript checks
- [ ] Make executable: `chmod +x .git/hooks/pre-commit`
- [ ] Test hook locally: attempt to commit .env file (should fail)
- [ ] Verification: Hook blocks commits with secrets

**Deliverable:** Pre-commit hook script created and tested

---

### Task 6.3: Update TypeScript configuration
- [ ] Review `build/config/tsconfig.json` for path aliases
- [ ] Add path aliases if helpful (optional):
  - `@/src`: `src/`
  - `@/test`: `test/`
  - `@/scripts`: `scripts/`
- [ ] Update import statements to use aliases (optional)
- [ ] Run `npm run typecheck` to verify
- [ ] Verification: No TypeScript errors

**Deliverable:** TypeScript path aliases configured (optional)

---

## Phase 7: Validation (1 hour)

### Task 7.1: Run all validation checks
- [ ] `npm run typecheck` → ✅ PASS
- [ ] `npm run lint` → ✅ PASS
- [ ] `npm run validate` → ✅ PASS
- [ ] `npm run test` → ✅ PASS
- [ ] `npm run build` → ✅ PASS
- [ ] Verification: All checks pass, no errors

**Deliverable:** All validation checks passing

---

### Task 7.2: CI/CD pipeline validation
- [ ] Push feature branch to GitHub
- [ ] Trigger GitHub Actions workflow
- [ ] Verify all jobs pass: lint, typecheck, schema, build, test
- [ ] Review workflow logs for any warnings
- [ ] Verification: GitHub Actions shows all green checks

**Deliverable:** CI/CD pipeline passes on feature branch

---

## Phase 8: Documentation & Completion (30 min)

### Task 8.1: Update comprehensive documentation
- [ ] Create `docs/architecture/folder-structure.md` (detailed explanation)
- [ ] Update `README.md` with new folder structure
- [ ] Update `docs/guides/QUICKSTART.md` with new navigation
- [ ] Add "Repository Structure" section to README
- [ ] Add "Security Rules" section to README
- [ ] Add links to skills in `openspec/skills/`
- [ ] Update CHANGELOG.md with feature details
- [ ] Create `CONTRIBUTING.md` if needed
- [ ] Verification: Documentation is accurate and links work

**Deliverable:** Comprehensive documentation updated

---

## Task Summary

| Task | Effort | Priority | Status | Owner |
|------|--------|----------|--------|-------|
| 1.1: Create feature branch | 5 min | P0 | Pending | - |
| 1.2: Create .env files | 10 min | P0 | Pending | - |
| 2.1: Repo structure skill | 30 min | P0 | ✅ Complete | - |
| 2.2: Security rules skill | 30 min | P0 | ✅ Complete | - |
| 3.1: Create folders | 10 min | P0 | Pending | - |
| 3.2: Add .gitkeep files | 5 min | P1 | Pending | - |
| 3.3: Create READMEs | 15 min | P1 | Pending | - |
| 3.4: Update .gitignore | 10 min | P0 | Pending | - |
| 4.1: Move configs | 15 min | P0 | Pending | - |
| 4.2: Move documentation | 15 min | P0 | Pending | - |
| 4.3: Reorganize tests | 15 min | P0 | Pending | - |
| 4.4: Copy skills | 10 min | P1 | Pending | - |
| 4.5: Move env templates | 10 min | P0 | Pending | - |
| 4.6: Verify integrity | 10 min | P0 | Pending | - |
| 5.1: Update src imports | 15 min | P0 | Pending | - |
| 5.2: Update package.json | 15 min | P0 | Pending | - |
| 5.3: Update CI/CD | 15 min | P0 | Pending | - |
| 5.4: Update doc links | 15 min | P0 | Pending | - |
| 6.1: Create CODEOWNERS | 10 min | P1 | Pending | - |
| 6.2: Create pre-commit hook | 15 min | P1 | Pending | - |
| 6.3: TypeScript paths | 10 min | P2 | Pending | - |
| 7.1: Validation checks | 30 min | P0 | Pending | - |
| 7.2: CI/CD pipeline | 20 min | P0 | Pending | - |
| 8.1: Documentation | 30 min | P0 | Pending | - |

---

## Completion Checklist

- [ ] All 24 tasks completed
- [ ] No blocked tasks remaining
- [ ] All validation checks pass locally
- [ ] CI/CD pipeline passes on feature branch
- [ ] Documentation updated and accurate
- [ ] Ready for PR review
- [ ] Ready for merge to main
- [ ] Ready for reuse in ai-dev-guardrails

---

## References

- [Proposal](./proposal.md)
- [Design](./design.md)
- [Repo Structure Skill](./../../openspec/skills/repo-structure.md)
- [Security Rules Skill](./../../openspec/skills/security-rules.md)

---

**Last Updated:** 2026-12-01  
**Status:** READY FOR IMPLEMENTATION
