# Git Workflow

**Remote:** GitHub (set up by Jayash)
**Branches:** `main` + `dev` only (D8)

---

## 1. Branches

```mermaid
gitGraph
    commit id: "chore: initial docs and scaffold"
    branch dev
    checkout dev
    commit id: "feat(identity): ..."
    commit id: "test(identity): ..."
    checkout main
    merge dev id: "Milestone 1"
    checkout dev
    commit id: "feat(patients): ..."
```

| Branch | Purpose | Who updates it |
|---|---|---|
| `main` | Stable, working code. Each merge is a finished milestone or a working set of features. | **Jayash only**, by merging `dev` |
| `dev` | Integration branch. All daily work. | Commits from Claude (when asked) and Jayash |

No feature branches for now. If that changes, use the prefixes in `naming_conventions.md` §6.1 and branch off `dev`.

---

## 2. Roles

| Action | Claude | Jayash |
|---|---|---|
| Edit code and docs on `dev` | ✔ | ✔ |
| `git add` / `git commit` on `dev` | ✔ when asked, or after asking "ready to commit?" | ✔ |
| Commit to `main` | ✘ never | via merge |
| `git push` | ✘ never | ✔ |
| Merge `dev` → `main` | ✘ never | ✔ |
| Rebase / force-push / delete branches / rewrite history | ✘ never | if needed |
| Create or close PRs | ✘ never | ✔ (optional) |

---

## 3. Commits

### 3.1 Format: Conventional Commits

```text
<type>(<scope>): <short imperative summary, lowercase>

<optional body: why this change, requirement IDs>

<trailer>
```

| Type | For |
|---|---|
| `feat` | New behaviour |
| `fix` | Bug fix |
| `refactor` | Code change without behaviour change |
| `test` | Tests only |
| `docs` | Documentation only |
| `chore` | Tooling, config, dependencies |
| `build` | Project files, package versions, CI |

**Scope** is the module, in lowercase: `identity`, `staff`, `patients`, `appointments`, `clinical`, `lab`, `pharmacy`, `billing`, `audit`, `reporting`, `ui`, `shared`. Leave it out for repo-wide changes.

Examples:

```text
feat(patients): add patient entity and EF configuration
feat(patients): add register patient endpoint

Implements FR-PAT-01, FR-PAT-02, BR-PAT-03.

test(appointments): cover overlapping booking rule
docs: add coding guidelines
```

### 3.2 Rules

1. **Small and focused:** one logical change per commit (an entity + configuration + migration; an endpoint; a page).
2. **Always working:** the solution builds and tests pass at every commit.
3. **Migrations** are committed with the entity/configuration change that produced them.
4. **Never commit secrets:** connection strings with passwords, JWT signing keys, `.env` files, user secrets.
5. **Review before committing:** `git status` and `git diff --staged`.

---

## 4. Daily flow

```powershell
git switch dev
```

```powershell
git pull
```

Work → build → test, then commit:

```powershell
git add -A
git commit -m "feat(patients): add patient search endpoint"
```

```powershell
git push
```

At the end of a milestone (Jayash):

```powershell
git switch main
git merge --no-ff dev -m "Merge dev: Milestone 1 - foundation and authentication"
git push
git switch dev
```

`--no-ff` keeps a visible merge commit per milestone on `main`, so its history reads as a list of milestones.

---

## 5. Tags

Tag `main` at each milestone: `v0.1.0` (Milestone 1), `v0.2.0`, ... `v1.0.0` when the v1 scope is complete.

```powershell
git tag -a v0.1.0 -m "Milestone 1: foundation and authentication"
git push --tags
```

---

## 6. What is ignored

See `.gitignore`: `bin/`, `obj/`, `.vs/`, `node_modules/`, `dist/`, `.env*` (except `.env.example`), `appsettings.Local.json`, local Claude settings. Secrets go in `dotnet user-secrets`.
