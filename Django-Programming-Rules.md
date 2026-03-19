# 🐍 Django Programming Rules

Backend architecture rules for the project.

These rules are mandatory.

---

## 📌 General Principles

- App-based architecture
- One responsibility per app
- No business logic in views
- Use services layer
- Use environment variables
- Use migrations
- Write tests

---

## 📂 Project Structure

```
backend/
│
├── config/
├── users/
├── transactions/
├── goals/
└── common/
```

Each feature must be inside its own app.

✅ Good

```
users/
transactions/
payments/
```

❌ Bad

```
core/
everything/
utils/
```

---

## ⚙️ Environment Variables

Required files:

```
.env
.env.example
```

Rules:

- Never commit secrets
- Never hardcode passwords
- Never hardcode API keys

Recommended packages:

```
django-environ
python-decouple
```

---

## ⚙️ Settings Structure

```
config/settings/
    base.py
    dev.py
    prod.py
```

Do not use one big `settings.py`.

---

## 📦 Imports Order

Order:

1. Python standard library
2. Django
3. Third party
4. Local apps

Example:

```python
import os

from django.db import models

from rest_framework import serializers

from users.models import User
```

---

## 🧩 Models Rules

- One model per entity
- Use `snake_case` fields
- Use `PascalCase` classes
- Use `related_name`
- Use `verbose_name`

Example:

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

Rules:

- No complex logic in models
- Always use migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## 📑 Serializers Rules

- One serializer per model
- No business logic
- Use validation methods

Example:

```python
class TransactionSerializer(serializers.ModelSerializer):

    class Meta:
        model = Transaction
        fields = "__all__"
```

Validation:

```python
def validate_amount(self, value):

    if value <= 0:
        raise serializers.ValidationError(
            "Amount must be positive"
        )

    return value
```

---

## 🎯 Views Rules

Views only handle HTTP.

❌ Bad

```
view → logic → model
```

✅ Good

```
view → service → model
```

Example:

```python
class TransactionViewSet(ModelViewSet):

    queryset = Transaction.objects.all()
    serializer_class = TransactionSerializer
```

Rule: No business logic in views.

---

## ⚙️ Services Layer (Required)

Structure:

```
transactions/
    models.py
    views.py
    serializers.py
    services.py
    urls.py
```

Example:

```python
def create_transaction(user, amount):

    return Transaction.objects.create(
        user=user,
        amount=amount,
    )
```

Rules:

- Logic goes in services
- Not in views

---

## 🌐 URLs Rules

Each app must have its own `urls.py`:

```
users/urls.py
transactions/urls.py
```

Main router:

```
config/urls.py
```

Example:

```python
urlpatterns = [
    path(
        "users/",
        include("users.urls")
    ),
]
```

---

## 🧪 Tests

Each app must have tests in `tests.py`.

Test coverage required for:

- Models
- Services
- Views

Run:

```bash
python manage.py test
```
