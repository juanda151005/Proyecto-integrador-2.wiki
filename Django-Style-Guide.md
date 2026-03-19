# 🎨 Django Style Guide

Code formatting and lint rules.

Equivalent to Prettier + ESLint for Django.

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| `black` | Code formatter |
| `isort` | Import order |
| `flake8` | Linter |
| `pytest` | Tests |
| `pre-commit` | Auto checks on commit |

---

## 📦 Installation

```bash
pip install black isort flake8 pytest pre-commit
```

---

## 🎯 Formatting Rules

Run before every commit:

```bash
black .
isort .
flake8
```

Rules:

- Line length = 88
- `snake_case` for variables and functions
- `PascalCase` for classes
- No unused imports

---

## 📦 Import Order

1. Python standard library
2. Django
3. Third party
4. Local apps

`isort` must enforce this automatically.

---

## ⚫ Black

Format code automatically.

```bash
black .
```

Never disable black for the project.

---

## 🧹 Flake8

Check for code errors and style violations.

```bash
flake8
```

Detects:

- Unused imports
- Bad practices
- Long lines
- Syntax errors

---

## 🔁 Pre-commit (Required)

Create `.pre-commit-config.yaml` in the project root:

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.0.0
    hooks:
      - id: black

  - repo: https://github.com/PyCQA/isort
    rev: 5.0.0
    hooks:
      - id: isort

  - repo: https://github.com/PyCQA/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
```

Install hooks:

```bash
pre-commit install
```

Runs automatically before every commit.

---

## ⏱️ When to Format

- Before commit
- Before PR
- Before merge to `dev`
- Before merge to `main`
- In CI pipeline

---

## ❌ Forbidden

- Business logic in views
- Secrets hardcoded in code
- Missing migrations
- One monolithic app
- One big `settings.py`
- Unformatted code
- No tests

---

## ✅ Required

- One app per feature
- Services layer
- Serializers
- Tests
- `.env` file
- `black`
- `flake8`
- `isort`
- `pre-commit`
- Clean commits
- PR review before merge
