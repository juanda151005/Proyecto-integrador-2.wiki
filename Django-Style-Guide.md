# 🎨 Django Style Guide

Code formatting rules.

Two tools. No exceptions.

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| `black` | Code formatter |
| `pre-commit` | Auto runs black before every commit |

---

## 📦 Installation

```bash
pip install black pre-commit
```

---

## ⚫ Black — Code Formatter

Black formats all Python code automatically.

It enforces:

- Line length = 88
- Double quotes
- Consistent spacing
- No style debates

### Run manually

```bash
# Format all files
black .

# Format a specific file
black apps/users/models.py

# Format a specific folder
black apps/transactions/
```

### Check without modifying

```bash
black --check .
```

Use this in CI to verify formatting without changing files.

---

## 🔁 Pre-commit — Required

Pre-commit runs `black` automatically before every commit.

This guarantees no unformatted code ever enters the repository.

### Setup (run once per project)

**1. Create `.pre-commit-config.yaml` in the project root:**

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 24.3.0
    hooks:
      - id: black
```

**2. Install the hooks:**

```bash
pre-commit install
```

Done. From this point, `black` runs automatically on every `git commit`.

### What happens on commit

```
git commit -m "feat: add transaction model"

black....................................................................Passed
[dev a1b2c3d] feat: add transaction model
```

If black finds issues, it fixes them and blocks the commit:

```
git commit -m "feat: add transaction model"

black....................................................................Failed
- hook id: black
- files were modified by this hook

Re-stage the files and commit again.
```

Then run:

```bash
git add .
git commit -m "feat: add transaction model"
```

### Run manually on all files

```bash
pre-commit run --all-files
```

---

## ⚠️ Before Every Commit (Mandatory)

These steps are required before any commit. No exceptions.

```bash
# 1. Format code
black .

# 2. Verify no issues remain
black --check .

# 3. Commit
git add .
git commit -m "type: description"
```

If `pre-commit` is installed, steps 1 and 2 run automatically.
Manual execution is required only if pre-commit is not set up.

---

## ❌ Forbidden

- Committing unformatted code
- Skipping `black` before a PR
- Disabling black with `# fmt: off` without team approval
- Pushing directly to `dev` or `main` without formatting

---

## ✅ Required

- `black` installed in every local environment
- `pre-commit` installed and active in every local environment
- All code formatted before commit
- All code formatted before PR
- CI must reject unformatted code
