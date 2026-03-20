# Reglas de Programación Django

Reglas de arquitectura backend para el proyecto. Estas reglas son obligatorias.

---

## Principios Generales

- Arquitectura basada en apps
- Una responsabilidad por app
- Sin lógica de negocio en las vistas
- Usar capa de servicios
- Usar variables de entorno
- Usar migraciones
- Escribir pruebas

---

## Estructura del Proyecto

```
backend/
│
├── config/
├── users/
├── transactions/
├── goals/
└── common/
```

Cada funcionalidad debe estar dentro de su propia app.

Correcto:

```
users/
transactions/
payments/
```

Incorrecto:

```
core/
everything/
utils/
```

---

## Variables de Entorno

Archivos requeridos:

```
.env
.env.example
```

Reglas:

- Nunca subir secretos al repositorio
- Nunca escribir contraseñas directamente en el código
- Nunca escribir claves de API directamente en el código

Paquetes recomendados:

```
django-environ
python-decouple
```

---

## Estructura de Settings

```
config/settings/
    base.py
    dev.py
    prod.py
```

No usar un único `settings.py`.

---

## Orden de Importaciones

Orden:

1. Librería estándar de Python
2. Django
3. Terceros
4. Apps locales

Ejemplo:

```python
import os

from django.db import models

from rest_framework import serializers

from users.models import User
```

---

## Modelos

Reglas:

- Un modelo por entidad
- Usar `snake_case` en los campos
- Usar `PascalCase` en las clases
- Usar `related_name`
- Usar `verbose_name`

Ejemplo:

```python
class Transaction(models.Model):

    amount = models.DecimalField(
        max_digits=10,
        decimal_places=2
    )

    user = models.ForeignKey(
        "users.User",
        on_delete=models.CASCADE,
        related_name="transactions"
    )
```

Reglas adicionales:

- Sin lógica compleja en los modelos
- Usar siempre migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## Serializadores

Reglas:

- Un serializador por modelo
- Sin lógica de negocio
- Usar métodos de validación

Ejemplo:

```python
class TransactionSerializer(serializers.ModelSerializer):

    class Meta:
        model = Transaction
        fields = "__all__"
```

Validación:

```python
def validate_amount(self, value):

    if value <= 0:
        raise serializers.ValidationError(
            "El monto debe ser positivo"
        )

    return value
```

---

## Vistas

Las vistas solo manejan HTTP.

Incorrecto:

```
vista → lógica → modelo
```

Correcto:

```
vista → servicio → modelo
```

Ejemplo:

```python
class TransactionViewSet(ModelViewSet):

    queryset = Transaction.objects.all()
    serializer_class = TransactionSerializer
```

Regla: Sin lógica de negocio en las vistas.

---

## Capa de Servicios (Obligatoria)

Estructura:

```
transactions/
    models.py
    views.py
    serializers.py
    services.py
    urls.py
```

Ejemplo:

```python
def create_transaction(user, amount):

    return Transaction.objects.create(
        user=user,
        amount=amount,
    )
```

Reglas:

- La lógica va en los servicios
- No en las vistas

---

## URLs

Cada app debe tener su propio `urls.py`:

```
users/urls.py
transactions/urls.py
```

Enrutador principal:

```
config/urls.py
```

Ejemplo:

```python
urlpatterns = [
    path(
        "users/",
        include("users.urls")
    ),
]
```

---

## Pruebas

Cada app debe tener pruebas en `tests.py`.

Cobertura de pruebas requerida para:

- Modelos
- Servicios
- Vistas

Ejecutar:

```bash
python manage.py test
```