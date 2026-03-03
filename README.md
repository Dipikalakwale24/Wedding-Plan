# Wedding Planner (Django)

A Django web application for managing weddings and vendor workflows.

This project supports two primary user roles:
- **Wedding owners/users**: create weddings and request vendors.
- **Vendors (also normal users with vendor records)**: create services and handle booking requests.
- **Admin/staff users**: can log in through the admin login path.

---

## Tech Stack

- Python
- Django (project generated with Django 5.x)
- SQLite (`db.sqlite3`)
- HTML templates + Django template rendering
- Static files in `static/`

---

## Project Structure

```text
21 Wedding_plan/
├── db.sqlite3
├── manage.py
├── README.md
├── static/
│   └── images/
├── template/
│   ├── addvendors.html
│   ├── admin_dashboard.html
│   ├── Admin.html
│   ├── applyed_vendors.html
│   ├── base.html
│   ├── dashboard.html
│   ├── home.html
│   ├── registration.html
│   ├── services.html
│   ├── User.html
│   ├── vendor_pending_list.html
│   ├── vendor_wedding_list.html
│   ├── vendor.html
│   ├── wedding.html
│   └── weddings.html
├── Wedding/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   └── migrations/
└── Wedding_plan/
    ├── settings.py
    ├── urls.py
    ├── wsgi.py
    └── asgi.py
```

---

## Core Features

- User/vendor login (`/vendor`) and logout (`/logout`).
- Admin/staff login (`/login`) restricted to `is_staff=True` users.
- User registration (`/Register`) with role selection.
- Create weddings (`/add-wedding`).
- Create vendor/service profiles (`/create-vendor`).
- List your services (`/services`).
- List your weddings (`/Weddings-view`).
- Add vendors to a wedding (`/wedding-vendor`, `/add-vendors/<id>/`).
- Remove selected vendor from wedding (`/delete-vendor/<id>/`).
- Vendor pending request view and confirmation flow:
  - `/my-vendor-list`
  - `/my-vendor-list/<id>/`
  - `/confirmation/<id>/`
- View confirmed requests:
  - `/check-confirmed`
  - `/check-confirm/<id>/`

---

## Data Model

Defined in `Wedding/models.py`.

### 1) `Wedding`
- `user` → FK to `auth.User`
- `name` (char)
- `date` (date)
- `location` (char)

### 2) `Vendor`
- `user` → FK to `auth.User`
- `name` (char)
- `service` (char)
- `contact_info` (text)

### 3) `select` (vendor selection/request table)
- `user` → FK to `auth.User`
- `wedding` → FK to `Wedding`
- `vendor` → FK to `Vendor`
- `status` (text, default `pending`, later set to `confirm`)

### 4) `profile`
- `user` → FK to `auth.User`
- `bio` (text)
- `name` (char)

---

## URL Routing

Project-level routes in `Wedding_plan/urls.py`:
- `/admin/` → Django admin
- `/` → includes `Wedding.urls`

App routes in `Wedding/urls.py`:

| Path | View | Name | Purpose |
|------|------|------|---------|
| `/` | `home` | `home` | Landing page |
| `/vendor` | `login_view` | `login` | User/vendor login |
| `/logout` | `logout_view` | `logout` | Logout |
| `/login` | `admin_login_view` | `Admin` | Staff/admin login |
| `/Register` | `Register_view` | `register` | Registration |
| `/add-wedding` | `add_wedding` | `wedding_add` | Create wedding |
| `/create-vendor` | `vendor_details` | `vendor_details` | Create vendor profile |
| `/services` | `service_list` | `services` | List user services |
| `/Weddings-view` | `weddings_view` | `weddings_view` | View user weddings |
| `/wedding-vendor` | `wedding_vendor` | `wedding_vendor` | Start vendor assignment |
| `/add-vendors/<int:pk>/` | `add_vendors` | `add_vendors` | Add vendor to wedding |
| `/delete-vendor/<int:pk>/` | `delete_vendor` | `delete_vendor` | Remove vendor selection |
| `/check-vendor-list` | `wedding_vendor_list` | `check_vendor_list` | Access wedding-wise vendor list |
| `/wedding-vendor-list/<int:pk>/` | `wedding_vendors_check` | `wedding_vendor_list` | Selected vendors for wedding |
| `/my-vendor-list/<int:pk>/` | `vendor_wedding_requests` | `vendor_wedding_requests` | Pending requests for vendor |
| `/my-vendor-list` | `my_vendor_list` | `my_vendor_list` | Vendor request dashboard |
| `/confirmation/<int:pk>/` | `vendor_confirmation` | `vendor_confirmation` | Confirm request |
| `/check-confirmed` | `check_confirmed` | `check_confirmed` | Confirmed requests section |
| `/check-confirm/<int:pk>/` | `confirmed_data` | `check_confirm_list` | Confirmed requests by vendor |

---

## Setup Instructions

### 1) Clone / open project

```bash
cd "21 Wedding_plan"
```

### 2) Create and activate virtual environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3) Install dependencies

```bash
pip install django
```

> If you add a `requirements.txt`, install with `pip install -r requirements.txt`.

### 4) Apply migrations

```bash
python manage.py migrate
```

### 5) Create admin/staff user (optional but recommended)

```bash
python manage.py createsuperuser
```

### 6) Run development server

```bash
python manage.py runserver
```

Open: `http://127.0.0.1:8000/`

---

## Settings Summary

From `Wedding_plan/settings.py`:
- `INSTALLED_APPS` includes `Wedding`
- Template directory: `template/`
- Static files directory: `static/`
- Media:
  - `MEDIA_URL = '/media/'`
  - `MEDIA_ROOT = BASE_DIR / 'media'`
- Database: SQLite (`db.sqlite3`)
- `DEBUG = True` (development mode)

---

## Typical Workflow

1. Register a user (`/Register`).
2. Login (`/vendor`) as user/vendor.
3. Create wedding (`/add-wedding`).
4. Create one or more vendor/service entries (`/create-vendor`).
5. Go to wedding-vendor flow (`/wedding-vendor`) and attach vendors to wedding.
6. Vendor checks pending requests in `/my-vendor-list` and confirms.
7. User/vendor can inspect confirmed data through `/check-confirmed` flows.

---

## Notes / Current Constraints

- URL names and path casing are mixed (e.g., `/Register`, `/Weddings-view`).
- Some template file names use uppercase letters (e.g., `Admin.html`, `User.html`) while views render lowercase names (`admin.html`, `user.html`), which can fail on case-sensitive filesystems.
- `SECRET_KEY` is currently hardcoded in settings and should be moved to environment variables for production.
- `DEBUG=True` is not suitable for production.

---

## Future Improvements (Suggested)

- Add `requirements.txt` with pinned versions.
- Add role-based permission checks and `@login_required` decorators to protected routes.
- Normalize model naming (`select` → `Selection`, `profile` → `Profile`) and improve status choices with enums.
- Add unit tests in `Wedding/tests.py`.
- Add production settings (`ALLOWED_HOSTS`, secret management, static/media serving strategy).

---

## License

No license file is currently present in this repository.
