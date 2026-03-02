# Cucu-Backend

A [Django](https://www.djangoproject.com/) REST API backend for the Cucu platform.

---

## Prerequisites

Make sure you have the following installed before getting started:

- [Python](https://www.python.org/) (v3.10 or higher)
- [Git](https://git-scm.com/)
- [pip](https://pip.pypa.io/en/stable/)
- A GitHub account with access to the [CUCU-chuka](https://github.com/CUCU-chuka) organization

---

## Getting Started

### 1. Clone the repository
```bash
git clone git@github.com:CUCU-chuka/cucu-backend.git
cd cucu-backend
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv

# On Linux/Mac
source venv/bin/activate

# On Windows
venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Set up environment variables
```bash
cp .env.example .env
```

Edit `.env` and fill in your values:
```
SECRET_KEY=your-secret-key
DEBUG=True
DATABASE_URL=your-database-url
```

### 5. Run migrations
```bash
python manage.py migrate
```

### 6. Start the development server
```bash
python manage.py runserver
```

API will be available at [http://localhost:8000](http://localhost:8000).

---

## Folder Structure
```
cucu-backend/
├── manage.py
├── requirements.txt
├── .env.example
├── config/              # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   ├── users/           # User auth & profiles
│   ├── api/             # API routes & serializers
│   └── ...              # Other feature apps
└── venv/                # Virtual environment (not committed)
```

---

## Git Workflow for Collaborators

> ⚠️ **`main` is a protected branch — never push directly to it.**  
> All changes must go through a Pull Request (PR).

### Step 1 — Stay up to date
```bash
git checkout main
git pull origin main
```

### Step 2 — Create your feature branch
```bash
git checkout -b feature/your-feature-name
```

Examples:
```bash
git checkout -b feature/user-authentication
git checkout -b fix/api-response-error
git checkout -b chore/update-requirements
```

### Step 3 — Make your changes
```bash
git add .
git commit -m "feat: describe what you changed"
```

**Commit message conventions:**
- `feat:` — new feature
- `fix:` — bug fix
- `chore:` — maintenance/config changes
- `refactor:` — code restructure, no feature change

### Step 4 — Push your branch
```bash
git push -u origin feature/your-feature-name
```

### Step 5 — Open a Pull Request

1. Go to the repo on GitHub
2. Click **"Compare & pull request"**
3. Add a clear title and description
4. Request a review from a teammate
5. Wait for approval before merging

---

## Running Tests
```bash
python manage.py test
```

---

## Resources

- [Django Docs](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [Git Branching Guide](https://www.atlassian.com/git/tutorials/using-branches)
