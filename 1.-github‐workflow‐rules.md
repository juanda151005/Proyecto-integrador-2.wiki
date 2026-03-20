# Reglas de Flujo de Trabajo en GitHub

Estas reglas definen cómo el equipo debe trabajar con ramas, commits y pull requests para mantener el repositorio limpio y consistente.

---

## Convención de Nombres para Ramas

Formato:

```
feature/<descripcion>
```

Reglas:

- Usar minúsculas
- Usar guiones `-` entre palabras
- Nombres cortos y claros

Ejemplos:

```
feature/user-login
feature/create-transaction
feature/add-permissions
feature/fix-validation-error
```

---

## Estructura de Ramas

| Rama | Propósito |
|------|-----------|
| `main` | Código listo para producción |
| `dev` | Rama de integración |
| `feature/*` | Trabajo de desarrollo |

---

## Flujo de Trabajo

```
dev → feature/xxx → Pull Request → dev → Pull Request → main
```

Reglas:

- Nunca hacer push directo a `main`
- Nunca hacer push directo a `dev`
- Siempre usar Pull Request
- Todo PR debe ser revisado

---

## Lista de Verificación para Pull Requests

Antes de crear un PR:

- [ ] Código formateado
- [ ] Pruebas pasando
- [ ] Sin prints de depuración
- [ ] Sin secretos en el código
- [ ] Sin importaciones sin uso
- [ ] Mensajes de commit correctos

---

## Buenas Prácticas para Commits

### Commits Pequeños

Cada commit debe hacer una sola cosa.

Correcto:

```
feat: add transaction model
```

Incorrecto:

```
feat: add model + fix bug + update view
```

---

## Tipos de Commit

| Tipo | Significado |
|------|-------------|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `update` | Mejoras |
| `refactor` | Reestructuración de código |
| `docs` | Documentación |
| `style` | Solo formato |
| `test` | Pruebas |
| `chore` | Configuraciones / dependencias |

---

## Formato de Commit

```
<tipo>: <acción>
```

Ejemplos:

```
feat: add user authentication
fix: resolve serializer validation error
update: improve transaction service
refactor: simplify user service logic
docs: add API documentation
style: format code with black
test: add transaction tests
chore: update dependencies
```

---

## Modo Imperativo

Escribir los mensajes de commit como comandos.

Correcto:

```
add login endpoint
```

Incorrecto:

```
added login endpoint
adds login endpoint
```
