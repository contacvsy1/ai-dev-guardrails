# Change Proposal: Repository Structure Reorganization

**Change ID:** `feat/reorganize-folder-structure`  
**Type:** Infrastructure & Governance  
**Milestone:** M1.5 (Post-Scaffold Reorganization)  
**Priority:** HIGH  
**Status:** PROPOSED  
**Date:** 2026-12-01

---

## 1. Motivation

**Current State:** Repository has mixed folder structure inherited from Astro bootstrap:
- Configuration files at root (astro.config.mjs, tsconfig.json, etc.)
- Scripts scattered (scripts/, build/, tests/)
- Documentation mixed with project files (QUICKSTART.md at root)
- No consistent pattern for new features

**Problem:**
- 🔴 Difficult to navigate for new developers
- 🔴 Scaling challenges as project grows
- 🔴 Inconsistent with other projects (ai-dev-guardrails, etc.)
- 🔴 Security rules/skills not easily discoverable
- 🔴 Build/deploy infrastructure not centralized
- 🔴 Difficult to enforce patterns across repositories

**Opportunity:**
- Create reusable **OpenSpec skills** for folder structure
- Establish consistent pattern across **all projects**
- Enable **automated governance & compliance checking**
- Improve **onboarding & navigation**
- Support **long-term scalability**

---

## 2. Proposed Solution

### Create Two New OpenSpec Skills

#### Skill 1: Repository Structure & Organization
- **Purpose:** Standardize folder layout across all projects
- **Scope:** Reusable across vsy-journal, ai-dev-guardrails, and future projects
- **Coverage:** 
  - Standard folder structure definition
  - Responsibility matrix for each folder
  - Gitignore strategy
  - Implementation checklist
  - Benefits & anti-patterns

#### Skill 2: Security Rules & Compliance
- **Purpose:** Enforce crisp, automatable security rules
- **Scope:** Reusable across all projects
- **Coverage:**
  - 10 core security rules (secrets, media, fixtures, etc.)
  - Automation tools (git-secrets, detect-secrets, ESLint)
  - Pre-commit hooks & CI integration
  - Security checklist
  - Emergency procedures

### Reorganize vsy-journal Repository

**New structure:**
```
vsy-journal/
├── src/                          # Application source
├── skills/                       # OpenSpec reusable skills
├── build/                        # Build configuration
├── deploy/                       # Deployment infrastructure
├── docs/                         # Documentation
├── test/                         # Testing
├── scripts/                      # Repository scripts
├── openspec/                     # OpenSpec artifacts
├── config/                       # Configuration files
└── templates/                    # OpenSpec templates
```

---

## 3. Success Criteria

- [ ] ✅ Create `openspec/skills/repo-structure.md` with full skill definition
- [ ] ✅ Create `openspec/skills/security-rules.md` with 10 rules + automation
- [ ] ✅ Reorganize vsy-journal to match new structure
- [ ] ✅ Update all import paths in source code
- [ ] ✅ Update all script references in package.json
- [ ] ✅ Update CI/CD workflows with new paths
- [ ] ✅ Create `.github/CODEOWNERS` with security rules
- [ ] ✅ Add pre-commit hook for security checks
- [ ] ✅ Update documentation (QUICKSTART.md, README.md)
- [ ] ✅ All checks pass: lint, typecheck, test, build, validate
- [ ] ✅ Create formal change specification (design.md)
- [ ] ✅ Create task breakdown (tasks.md)
- [ ] ✅ Ready for reuse in ai-dev-guardrails

---

## 4. Scope & Impact

### In Scope
- Create OpenSpec skills (repo-structure.md, security-rules.md)
- Reorganize vsy-journal folder structure
- Update all paths and references
- Add security tooling & pre-commit hooks
- Create CODEOWNERS file
- Update documentation

### Out of Scope
- Migrate existing projects (ai-dev-guardrails) — separate task
- Implement all security tooling setup — separate task
- Code refactoring beyond path updates

### Dependencies
- OpenSpec framework (already in place)
- Existing tests must continue to pass
- Build must remain reproducible

### Risks
- **Path updates:** May break references if incomplete
- **Build validation:** Must test after migration
- **Developer impact:** Requires communication
- **Reversibility:** Can roll back if needed

---

## 5. Assumptions

1. Node.js v20+ LTS available
2. All team members have git >= 2.30
3. No active work on feature branches during migration
4. CI/CD can be updated without downtime
5. Synthetic fixtures remain valid after migration

---

## 6. High-Level Approach

**Phase 1: Skill Creation** (1 hour)
- Create `openspec/skills/repo-structure.md`
- Create `openspec/skills/security-rules.md`
- Document reusability & usage

**Phase 2: Folder Reorganization** (2 hours)
- Create new folder structure
- Move files to appropriate locations
- Update .gitignore

**Phase 3: Path Updates** (2 hours)
- Update TypeScript imports in src/
- Update package.json scripts
- Update CI/CD workflows

**Phase 4: Security Tooling** (1 hour)
- Add git-secrets or detect-secrets
- Create pre-commit hook
- Create .github/CODEOWNERS

**Phase 5: Validation** (1 hour)
- npm run lint
- npm run typecheck
- npm run validate
- npm run test
- npm run build

**Phase 6: Documentation & Commit** (1 hour)
- Update README.md with new structure
- Update QUICKSTART.md with navigation
- Commit as formal change
- Ready for review

---

## 7. Next Steps

1. ✅ Create formal design specification (design.md)
2. ✅ Create detailed task breakdown (tasks.md)
3. ⏳ Implement reorganization
4. ⏳ Validate all checks pass
5. ⏳ Create PR for review
6. ⏳ Merge to main when approved
7. ⏳ Apply same pattern to ai-dev-guardrails

---

## 8. References

- [OpenSpec Framework](./../../README.md)
- [Engineering Guardrails](./../../specs/engineering-guardrails/spec.md)
- [Milestone 1 Report](./../../MILESTONE_1_REPORT.md)
- Proposed Skills:
  - [Repository Structure Skill](./../../openspec/skills/repo-structure.md)
  - [Security Rules Skill](./../../openspec/skills/security-rules.md)

---

**Decision Record:** This proposal was created to address repository organization and security governance as identified in Milestone 1 completion.

**Approval Required:** @engineering-team, @devops-team, @security-team

**Author:** Copilot OpenSpec Agent  
**Created:** 2026-12-01
