# Development Workflow & Process Guidelines

This document defines the development workflow, branching strategy, and specification management process for the SelfService-S7-API project.

## Table of Contents
1. [GitFlow Strategy](#gitflow-strategy)
2. [Specification Management](#specification-management)
3. [Branch Creation Rules](#branch-creation-rules)
4. [Specification Workflow](#specification-workflow)
5. [Commit & Push Policy](#commit--push-policy)
6. [Clarification Process](#clarification-process)

---

## GitFlow Strategy

This project uses **GitFlow** for branch management.

### Branch Structure

```
main
  └─ Production-ready code

develop
  └─ Integration branch for features
      ├─ feature/001_login-migration
      ├─ feature/002_token-validation
      └─ feature/003_base-address-endpoint
```

### Branch Types
- **main**: Production-ready, stable code
- **develop**: Integration branch, latest development changes
- **feature/###_spec-name**: Feature branches for each specification
- **hotfix/###_description**: Critical fixes for production (if needed)
- **release/vX.Y.Z**: Release preparation branches (if needed)

---

## Specification Management

### Specs Directory Structure

All specifications are stored in a dedicated `specs/` directory at the project root:

```
Migración-SelfService-S7-Backend/
├── specs/
│   ├── 001_login-migration/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   ├── tasks.md
│   │   └── checklist.md
│   ├── 002_token-validation/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   └── 003_base-address-endpoint/
│       └── spec.md
├── .specify/
├── src/
├── tests/
└── documentation/
```

### Specification Naming Convention

**Format**: `###_spec-name`

- `###`: 3-digit correlative number (001, 002, 003, ...)
- `spec-name`: Kebab-case descriptive name

**Examples**:
- ✅ `001_login-migration`
- ✅ `002_token-validation`
- ✅ `003_user-repository-implementation`
- ❌ `1_login` (missing leading zeros)
- ❌ `001_LoginMigration` (not kebab-case)

### Automatic Numbering

The next specification number is determined automatically by:
1. Reading existing spec directories in `specs/`
2. Finding the highest number (e.g., `002`)
3. Incrementing by 1 (e.g., `003`)

**Example**:
```
Existing: specs/001_login/, specs/002_token/
Next spec will be: specs/003_new-feature/
```

---

## Branch Creation Rules

### CRITICAL: Only Start from develop or main

**RULE**: New specifications can ONLY be started when the current branch is `develop` or `main`.

**Verification before starting a spec**:
```bash
# Check current branch
git branch --show-current

# If not on develop or main, switch first
git checkout develop
```

**Why**: Ensures feature branches are based on the latest stable code, preventing merge conflicts and outdated base branches.

### Automatic Branch Creation

When starting a new specification with `/speckit.specify`:

1. **Verify** current branch is `develop` or `main`
2. **Create** new feature branch: `feature/###_spec-name`
3. **Switch** to the new branch
4. **Create** spec directory: `specs/###_spec-name/`
5. **Notify** user of branch creation

**Example**:
```bash
# Starting spec "login-migration" from develop
Current branch: develop

→ Creating branch: feature/001_login-migration
→ Creating directory: specs/001_login-migration/
→ Ready to work on spec 001
```

---

## Specification Workflow

### Step 1: Initialize Specification

**Command**: `/speckit.specify`

**Before execution, verify**:
- [ ] Current branch is `develop` or `main`
- [ ] User provided spec name (if not, ask)
- [ ] Spec number is automatically determined
- [ ] Ask clarifying questions for critical/important points

**Actions**:
1. Check current branch
2. Determine next spec number (e.g., `003`)
3. If spec name not provided, ASK user for it
4. Ask clarifying questions about the feature/spec
5. Create feature branch: `feature/003_spec-name`
6. Create spec directory: `specs/003_spec-name/`
7. Generate `spec.md` based on user input

### Step 2: Plan Implementation

**Command**: `/speckit.plan`

**Actions**:
1. Read `specs/###_spec-name/spec.md`
2. Generate implementation plan
3. Save to `specs/###_spec-name/plan.md`

### Step 3: Generate Tasks

**Command**: `/speckit.tasks`

**Actions**:
1. Read `spec.md` and `plan.md`
2. Generate actionable tasks
3. Save to `specs/###_spec-name/tasks.md`

### Step 4: Implement

**Command**: `/speckit.implement`

**Actions**:
1. Read `tasks.md`
2. Execute tasks one by one
3. Update task status as completed

---

## Commit & Push Policy

### Manual Commits by Owner

**CRITICAL RULE**: Claude Code will NOT create commits or push to remote automatically.

**Owner Responsibilities**:
- Review changes made by Claude
- Stage files: `git add <files>`
- Create commits: `git commit -m "message"`
- Push to remote: `git push origin feature/###_spec-name`

**Why**: Gives the owner full control over what gets committed and when. Prevents accidental commits of unwanted changes.

### Claude Code Actions

Claude Code WILL:
- ✅ Create feature branches
- ✅ Switch between branches (when instructed)
- ✅ Create/modify files
- ✅ Suggest commit messages

Claude Code will NOT:
- ❌ Run `git add`
- ❌ Run `git commit`
- ❌ Run `git push`
- ❌ Create pull requests automatically

### Suggested Commit Message Format

Claude will suggest commit messages following Conventional Commits:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): implement login use case

- Add LoginUseCase with credential validation
- Integrate with User_GetAuthenticationData SP
- Add transaction management

Spec: 001_login-migration

---

test(auth): add unit tests for LoginUseCase

Spec: 001_login-migration

---

docs(spec): update 001_login-migration spec with JWT details

Spec: 001_login-migration
```

---

## Clarification Process

### CRITICAL: Always Ask, Never Assume

When starting a new specification or evaluating requirements, Claude Code MUST ask clarifying questions for:

**Critical Points**:
- Architecture decisions (which pattern to use, where to place logic)
- Database operations (which SPs to call, new tables needed)
- API contracts (exact request/response formats)
- Security concerns (authentication methods, token handling)
- Error handling strategies
- Performance requirements

**Important Points**:
- Validation rules
- Business logic specifics
- Edge cases handling
- Third-party integrations
- Configuration requirements

### Question Format

Use `AskUserQuestion` tool to ask structured questions:

**Example**:
```
Question 1: Which authentication mode should LoginUseCase support in Phase 1?
Options:
  - Local authentication only (password decryption)
  - Local + Azure AD
  - All modes (Local, Azure AD, Active Directory)

Question 2: Should we validate email format in the Email value object?
Options:
  - Yes, strict validation (regex pattern)
  - Yes, basic validation (contains @)
  - No validation, trust database data

Question 3: What should happen if User_SharedData_Get fails after successful login?
Options:
  - Rollback transaction and return error
  - Continue with partial user data
  - Retry the SP call
```

### When NOT to Ask

Don't ask about:
- Code formatting preferences (follow constitution/patterns.md)
- File naming conventions (already defined)
- Architecture principles (already in constitution)
- Standard .NET practices (use best practices)

---

## Workflow Example

### Complete Flow: From Spec to Implementation

```bash
# 1. Verify current branch
git branch --show-current
# Output: develop ✅

# 2. User: /speckit.specify
# Claude asks for spec name if not provided
User: "Create spec for login migration"
Claude: "What should I name this spec? (e.g., login-migration, user-authentication)"
User: "login-migration"

# 3. Claude asks clarifying questions
Claude: [Shows AskUserQuestion with 3-5 questions about critical points]
User: [Answers questions]

# 4. Claude creates branch and spec
→ Creating branch: feature/001_login-migration
→ Creating directory: specs/001_login-migration/
→ Generating spec.md...
✅ Spec 001_login-migration created

# 5. User: /speckit.plan
→ Reading spec.md...
→ Generating plan.md...
✅ Plan created

# 6. User: /speckit.tasks
→ Reading spec.md and plan.md...
→ Generating tasks.md...
✅ 12 tasks created

# 7. User: /speckit.implement
→ Executing tasks...
→ Task 1/12: Create User entity... ✅
→ Task 2/12: Create Email value object... ✅
...

# 8. Owner commits and pushes (manually)
git add specs/001_login-migration/
git add src/SelfService.Domain/Entities/User.cs
git add src/SelfService.Domain/ValueObjects/Email.cs
git commit -m "feat(domain): implement User entity and Email value object

- Add User entity with factory method
- Add Email value object with validation
- Follow hexagonal architecture patterns

Spec: 001_login-migration"

git push origin feature/001_login-migration

# 9. Create PR (manually via GitHub/GitLab)
# 10. Code review
# 11. Merge to develop
# 12. Eventually merge develop to main
```

---

## Verification Checklist

Before starting a new spec:
- [ ] Current branch is `develop` or `main`
- [ ] Spec name is provided or asked
- [ ] Spec number is automatically determined
- [ ] `specs/` directory exists at project root
- [ ] Clarifying questions asked for critical points
- [ ] Branch naming follows `feature/###_spec-name` format
- [ ] Owner understands they must commit/push manually

During spec work:
- [ ] All changes are in feature branch
- [ ] Spec files are in `specs/###_spec-name/` directory
- [ ] Code follows constitution principles
- [ ] Tests are written (if applicable per testing.md)
- [ ] Owner reviews changes before committing

---

## Directory Structure Summary

```
Migración-SelfService-S7-Backend/
├── specs/                          # All specifications (NEW)
│   ├── 001_login-migration/
│   │   ├── spec.md                 # Feature specification
│   │   ├── plan.md                 # Implementation plan
│   │   ├── tasks.md                # Task breakdown
│   │   └── checklist.md            # Quality checklist
│   └── 002_token-validation/
│       └── ...
├── .specify/                       # SpecKit configuration
│   ├── memory/
│   │   ├── constitution.md         # Project constitution
│   │   ├── workflow.md             # This file
│   │   ├── architecture.md
│   │   ├── database.md
│   │   ├── api-contracts.md
│   │   ├── patterns.md
│   │   └── testing.md
│   └── templates/
├── src/                            # Source code
├── tests/                          # Tests
├── documentation/                  # Project documentation
├── .git/                           # Git repository
├── .gitignore
├── CLAUDE.md                       # Claude Code instructions
└── README.md
```

---

**Last Updated**: 2026-03-13
**Related**: `constitution.md`, `testing.md`
