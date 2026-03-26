# Guía de Estilo Django

Reglas de formato de código.
Dos herramientas. Sin excepciones.

---

## Herramientas

| Herramienta | Propósito |
|-------------|-----------|
| `black` | Formateador de código |
| `pre-commit` | Ejecuta black automáticamente antes de cada commit |

---

## Instalación

```bash
pip install black pre-commit
```

---

## Black — Formateador de Código

Black formatea todo el código Python automáticamente.

Aplica:

- Longitud de línea = 200
- Comillas dobles
- Espaciado consistente
- Sin debates de estilo

### Ejecutar manualmente

```bash
# Formatear todos los archivos
black .

# Formatear un archivo específico
black apps/users/models.py

# Formatear una carpeta específica
black apps/transactions/
```

### Verificar sin modificar

```bash
black --check .
```

Usar esto en CI para verificar el formato sin modificar archivos.

---

## Pre-commit — Obligatorio

Pre-commit ejecuta `black` automáticamente antes de cada commit.

Esto garantiza que ningún código sin formatear entre al repositorio.

### Configuración (ejecutar una vez por proyecto)

**1. Crear `.pre-commit-config.yaml` en la raíz del proyecto:**

```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 24.3.0
    hooks:
      - id: black
```

**2. Instalar los hooks:**

```bash
pre-commit install
```

Listo. A partir de este punto, `black` se ejecuta automáticamente en cada `git commit`.

### Qué ocurre al hacer commit

```
git commit -m "feat: add transaction model"
black....................................................................Passed
[dev a1b2c3d] feat: add transaction model
```

Si black encuentra problemas, los corrige y bloquea el commit:

```
git commit -m "feat: add transaction model"
black....................................................................Failed
- hook id: black
- files were modified by this hook
Re-stage the files and commit again.
```

Luego ejecutar:

```bash
git add .
git commit -m "feat: add transaction model"
```

### Ejecutar manualmente sobre todos los archivos

```bash
pre-commit run --all-files
```

---

## Antes de Cada Commit (Obligatorio)

Estos pasos son obligatorios antes de cualquier commit. Sin excepciones.

```bash
# 1. Formatear el código
black .

# 2. Verificar que no queden problemas
black --check .

# 3. Hacer commit
git add .
git commit -m "tipo: descripcion"
```

Si `pre-commit` está instalado, los pasos 1 y 2 se ejecutan automáticamente.
La ejecución manual solo es necesaria si pre-commit no está configurado.

---

## Prohibido

- Hacer commit de código sin formatear
- Omitir `black` antes de un PR
- Deshabilitar black con `# fmt: off` sin aprobación del equipo
- Hacer push directo a `dev` o `main` sin formatear

---

## Obligatorio

- `black` instalado en cada entorno local
- `pre-commit` instalado y activo en cada entorno local
- Todo el código formateado antes del commit
- Todo el código formateado antes del PR
- El CI debe rechazar código sin formatear