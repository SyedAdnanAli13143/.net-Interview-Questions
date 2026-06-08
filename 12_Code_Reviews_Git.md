# Code Reviews, Git & Team Workflow
## AKSiQ Interview Prep — JD: "Code Reviews, Branching Strategies, Coding Standards"

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **Code Review** | Another developer checks your code before it's merged — catches bugs and improves quality |
| **Pull Request (PR)** | A request to merge your branch into the main branch — reviewed before merging |
| **Branching Strategy** | Rules for how your team creates and merges branches |
| **Git Flow** | A branching model with main, develop, feature, release, and hotfix branches |
| **Trunk-Based** | Everyone commits to main frequently, uses feature flags for unfinished work |
| **Merge Conflict** | Two people changed the same line — Git can't auto-merge, you fix it manually |
| **Rebase** | Replay your commits on top of the latest main — cleaner history |
| **Squash** | Combine multiple commits into one before merging — cleaner log |

---

## Q1: Git Branching Strategy

### Git Flow (Most Common in Enterprise)

```
main ────────────────────────────────────── (production code)
  │
  └── develop ────────────────────────────── (integration branch)
        │         │          │
        └── feature/login    └── feature/orders
              (your work)         (teammate's work)

Merge flow:
  feature → develop → release → main
                                  ↑
                              hotfix (urgent production fixes)
```

### Trunk-Based Development (Simpler)

```
main ──●──●──●──●──●──●──●──●──●── (everyone commits frequently)
         │         │
       short-lived feature branches (max 1-2 days)
       feature flags hide unfinished work
```

**Your answer:** "We use Git Flow at CodeForce. Feature branches for new work, develop for integration, main for production. All merges go through pull requests with code review."

---

## Q2: Git Commands You Must Know

```bash
# Daily workflow
git checkout -b feature/add-order-api     # Create new branch
git add .                                   # Stage changes
git commit -m "Add order creation endpoint" # Commit
git push origin feature/add-order-api      # Push to remote

# Stay up to date
git fetch origin                            # Download latest changes
git rebase origin/develop                   # Put your changes on top

# Merge conflict resolution
git merge develop                           # Merge develop into your branch
# Fix conflicts in files
git add .                                   # Stage resolved files
git commit                                  # Complete merge

# Undo mistakes
git stash                                   # Temporarily save uncommitted changes
git stash pop                               # Restore stashed changes
git reset --soft HEAD~1                     # Undo last commit, keep changes staged
git revert <commit-hash>                    # Create a new commit that undoes a specific commit

# View history
git log --oneline --graph                   # Visual commit history
git blame <file>                            # Who changed each line
```

---

## Q3: How do you do Code Reviews?

### What to Check

| Category | What to Look For |
|----------|-----------------|
| **Correctness** | Does the code do what it's supposed to? Edge cases handled? |
| **Security** | SQL injection? XSS? Hardcoded secrets? Proper auth checks? |
| **Performance** | N+1 queries? Missing async? Loading too much data? |
| **Readability** | Clear variable names? No unnecessary complexity? |
| **Tests** | Are new features tested? Do existing tests still pass? |
| **Design** | Does it follow SOLID? Is it in the right layer? |
| **Standards** | Naming conventions? Consistent formatting? |

### Code Review Best Practices

```
DO:
  ✓ Review within 24 hours (don't block teammates)
  ✓ Focus on logic, security, and design — not style (linters handle style)
  ✓ Ask questions instead of demanding changes: "What about X scenario?"
  ✓ Praise good code — "Nice approach here!"
  ✓ Keep PRs small (< 400 lines ideally)

DON'T:
  ✗ Approve without reading the code
  ✗ Be harsh — "This is terrible" → "Consider using X pattern for Y reason"
  ✗ Nitpick formatting — let tools handle it
  ✗ Block merge for personal preference if code is correct
```

**Your answer:** "I review PRs daily. I check for correctness, security (especially SQL injection and auth bypasses), performance (N+1 queries, missing async), and whether it follows our architecture patterns. I provide constructive feedback with suggestions, not just criticism."

---

## Q4: Commit Message Convention

```
Format: <type>(<scope>): <short description>

Types:
  feat:     New feature
  fix:      Bug fix
  refactor: Code restructuring (no behavior change)
  test:     Adding tests
  docs:     Documentation
  chore:    Build, CI, dependency updates

Examples:
  feat(orders): add order creation endpoint
  fix(auth): prevent token expiry race condition
  refactor(orders): extract validation to separate service
  test(orders): add unit tests for CreateOrder
```

---

## Q5: PR Template

```markdown
## What does this PR do?
Add order creation endpoint with validation and email notification.

## Changes
- Added POST /api/orders endpoint
- Added CreateOrderValidator using FluentValidation
- Added unit tests for OrderService.CreateOrder
- Added email notification on order creation

## How to test
1. POST /api/orders with valid body → should return 201
2. POST /api/orders with invalid body → should return 400
3. Check that confirmation email is sent

## Checklist
- [x] Unit tests added
- [x] Integration tests pass
- [x] No security issues
- [x] Code follows project conventions
```

---

## Q6: Handling Merge Conflicts

```
Why they happen:
  You changed line 10 of OrderService.cs
  Your teammate ALSO changed line 10 of OrderService.cs
  Git doesn't know which change to keep → CONFLICT

How to resolve:
  1. Git marks the conflict:
     <<<<<<< HEAD (your changes)
     var total = order.Items.Sum(i => i.Price);
     =======
     var total = order.Items.Sum(i => i.Price * i.Quantity);
     >>>>>>> develop (their changes)

  2. Pick the correct version (or combine both)
  3. Remove the conflict markers
  4. Stage and commit

Prevention:
  - Pull/rebase from develop frequently
  - Keep PRs small and focused
  - Communicate with team about shared files
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| Git Flow | feature → develop → release → main |
| Trunk-Based | Short branches, frequent merges, feature flags |
| Code Review | Correctness, security, performance, readability, tests |
| PR size | < 400 lines ideal — easier to review |
| Commits | type(scope): description — feat, fix, refactor, test |
| Conflicts | Pull frequently, small PRs, communicate about shared files |
