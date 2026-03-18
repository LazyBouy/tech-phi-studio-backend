# CLAUDE.md — Backend Instructions

> Place this file in the `/backend` directory.
> Claude Code reads this alongside the root CLAUDE.md.

---

## 🐍 Backend Stack

| Tool                  | Version / Choice           | Notes                                      |
|-----------------------|----------------------------|--------------------------------------------|
| Framework             | Django 5.x                 | Latest stable                              |
| API Layer             | Django REST Framework (DRF)| Primary API for React frontend             |
| CMS                   | Wagtail (confirmed)        | Headless, Wagtail API v2 consumed by Next.js |
| Database              | Two PostgreSQL databases via `DATABASE_ROUTERS` | `tech_phi_cms` (default) for Wagtail; `tech_phi_app` (app_db) for custom apps. Never SQLite in production. No cross-database foreign keys. |
| Auth                  | JWT in httpOnly cookies — djangorestframework-simplejwt + dj-rest-auth + django-allauth (confirmed) | Wagtail admin keeps Django sessions — do NOT change |
| Admin UI (CMS)        | Wagtail Admin              | Page tree, StreamField editor, publishing workflow. Do NOT replace with django-unfold. |
| Admin UI (custom apps)| django-unfold              | technologies, quiz, contact, users. Do NOT use for CMS content. |
| Task Queue            | Celery + Redis (if needed) | Only add when async tasks are confirmed    |
| Media Storage         | TBD (local vs S3)          | Confirm before wiring up                   |
| Environment Config    | django-environ             | All secrets via `.env`, never hardcoded    |

---

## 🏛️ Django Project Structure

```
/backend
├── CLAUDE.md         ← You are here
├── manage.py
├── config/                   ← Django project settings package
│   ├── __init__.py
│   ├── settings/
│   │   ├── base.py           ← Shared settings
│   │   ├── development.py    ← Dev overrides
│   │   └── production.py     ← Prod overrides
│   ├── urls.py               ← Root URL config
│   └── wsgi.py
├── apps/                     ← All Django apps live here
│   ├── cms/                  ← Wagtail page models, StreamField, snippets
│   ├── technologies/         ← Technology stack data (categories, icons)
│   ├── quiz/                 ← Quiz flow, submissions, results
│   ├── contact/              ← Contact form submissions
│   └── users/                ← JWT auth, client portal access
├── requirements/
│   ├── base.txt
│   ├── development.txt
│   └── production.txt
└── .env.example
```

---

## 📦 App Creation Rules

When creating a new Django app:
1. Place it inside `/backend/apps/` — never at the project root level.
2. Register it in `INSTALLED_APPS` as `'apps.appname'`.
3. Create a dedicated `serializers.py`, `views.py`, `urls.py`, and `tests.py` immediately.
4. Never put business logic in views — use service functions in `services.py`.

---

## 🗄️ Database & Migration Rules

- **Always review a migration before applying it** — show me the migration file first.
- Never use `makemigrations --merge` without explaining what conflict is being resolved.
- Never delete or squash a migration without explicit discussion.
- **Dual-database setup**: Migrations must always be applied to both databases separately:
  ```bash
  python manage.py migrate --database=default   # CMS tables (tech_phi_cms)
  python manage.py migrate --database=app_db    # Application tables (tech_phi_app)
  ```
  Never use cross-database foreign keys. Cross-references between databases are handled in Python (serializers or service functions only).
- Every model must have:
  - `created_at = models.DateTimeField(auto_now_add=True)`
  - `updated_at = models.DateTimeField(auto_now=True)`
  - A meaningful `__str__` method
  - A `Meta` class with `verbose_name` and `verbose_name_plural`

```python
# Model template — follow this structure always
class PageSection(models.Model):
    title = models.CharField(max_length=255)
    body = models.TextField(blank=True)
    order = models.PositiveIntegerField(default=0)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        verbose_name = "Page Section"
        verbose_name_plural = "Page Sections"
        ordering = ["order"]

    def __str__(self):
        return self.title
```

---

## 🔌 REST API Design Rules

### URL Structure
All API endpoints must follow this pattern:
```
/api/v1/{resource}/          ← List + Create
/api/v1/{resource}/{id}/     ← Retrieve, Update, Destroy
/api/v1/{resource}/{id}/{nested-resource}/  ← Nested resources
```

### Serializer Rules
- Every API response must have a corresponding serializer — never serialize models manually.
- Read and write serializers should be **separate classes** when input ≠ output:
  ```python
  class PageSectionReadSerializer(serializers.ModelSerializer): ...
  class PageSectionWriteSerializer(serializers.ModelSerializer): ...
  ```
- Never expose internal fields (like raw foreign keys) — always use nested serializers or `SlugRelatedField`.

### ViewSet Rules
- Use `ModelViewSet` for standard CRUD; use `APIView` only for custom logic.
- Every endpoint must declare explicit `permission_classes` — never rely on defaults.
- Every viewset must implement `get_queryset` explicitly, never assume `self.queryset`.

### API Contract Freeze
- Once a React component is wired to an endpoint, **that endpoint's response shape is frozen**.
- To change it, you must: notify me, update the TypeScript interface in the frontend, and version the endpoint if it's a breaking change.

---

## 📝 CMS Architecture (Wagtail — confirmed)

### Page Model Rules
- Every editable page type gets its own Wagtail `Page` subclass.
- Content blocks must use `StreamField` for maximum editorial flexibility.
- Always define `content_panels` for the Wagtail admin.

```python
from wagtail.models import Page
from wagtail.fields import StreamField
from wagtail.blocks import CharBlock, RichTextBlock
from wagtail.admin.panels import FieldPanel

class LandingPage(Page):
    body = StreamField([
        ('heading', CharBlock(max_length=200)),
        ('rich_text', RichTextBlock()),
    ], use_json_field=True)

    content_panels = Page.content_panels + [
        FieldPanel('body'),
    ]
```

### Wagtail API
- Enable the Wagtail API (`wagtail.api.v2`) to serve page content to React.
- All page models must register with the `PagesAPIViewSet`.
- The React frontend consumes Wagtail content via the API — **never via Django templates**.

---

## 🔐 Security Rules

- All secrets (SECRET_KEY, DB passwords, API keys) via `.env` only — never in source code.
- CORS must be explicitly configured with `django-cors-headers` — whitelist only.
- CSRF protection must remain enabled for session auth; document clearly if using JWT.
- `DEBUG=True` must never reach production — enforced in `production.py`.
- All file upload endpoints must validate file type and size server-side.

---

## 🧪 Testing Requirements

- Every model: test `__str__`, `save()` behavior, and any custom methods.
- Every API endpoint: test authenticated + unauthenticated access, valid + invalid payloads.
- Use `pytest-django` and `factory_boy` for fixtures — never hardcode test data.
- Aim for 80%+ coverage on `apps/` before any deployment.

```python
# Test structure template
class PageSectionAPITest(APITestCase):
    def setUp(self):
        self.user = UserFactory()
        self.client.force_authenticate(user=self.user)

    def test_list_returns_200(self):
        response = self.client.get('/api/v1/sections/')
        self.assertEqual(response.status_code, 200)

    def test_unauthenticated_returns_401(self):
        self.client.logout()
        response = self.client.get('/api/v1/sections/')
        self.assertEqual(response.status_code, 401)
```

---

## 🚫 Backend Anti-Patterns to Avoid

- No business logic in serializers or views — use `services.py`
- No raw SQL unless absolutely necessary and reviewed by me
- No `objects.all()` without pagination in list endpoints
- No N+1 queries — always use `select_related` / `prefetch_related`
- No `print()` statements — use Python's `logging` module
- No hardcoded user IDs, content IDs, or slugs in code
