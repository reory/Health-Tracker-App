# Contributing to Health Tracker

Thank you for your interest in contributing to **Health Tracker**.

Health Tracker is a desktop application built with **Python**, **Flet**, **SQLite**, and a layered architecture designed for maintainability, scalability, and clarity.

Contributions of all kinds are welcome, including:

- Bug fixes
- New features
- Refactoring
- Documentation improvements
- Testing enhancements
- Accessibility and usability improvements

---

## 🚀 Getting Started

### Fork and Clone the Repository

```bash
git clone https://github.com/<your-username>/Health-Tracker-App.git
cd Health-Tracker-App
```

### Install UV

```bash
pip install uv
```

### Create the Environment and Install Dependencies

```bash
uv sync
```

### Activate the Virtual Environment

```bash
# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

---

## 🧑🏽‍💻 Running the Application

Launch the application:

```bash
uv run python main.py
```

---

## 🧪 Testing

Run the test suite:

```bash
uv run pytest
```

Please ensure tests and linting pass before opening a Pull Request.

---

## 🧱 Project Architecture Overview

Health Tracker follows a layered architecture designed to keep responsibilities clearly separated.

### 🎨 UI Layer (Flet Views)

**Location:** `screens/`

Responsibilities:

- Rendering user interfaces
- User interactions
- Navigation callbacks

Guidelines:

- Each screen should return an `ft.View`
- Keep UI code focused on presentation
- Avoid business logic inside views

---

### 📦 TypedPage

**Location:** `ui_types/typed_page.py`

A custom `ft.Page` implementation that exposes:

- Repositories
- Services
- Navigation callbacks
- Shared application state

Screens should access dependencies through the `TypedPage` object rather than global variables.

---

### 🔧 Services Layer

**Location:** `services/`

Responsibilities:

- Scheduling logic
- Reminder generation
- Notification handling
- Analytics and processing logic

Guidelines:

- Services should remain UI-agnostic where possible
- Prefer dependency injection
- Keep business logic out of repositories and views

**Exception:**

`NotificationService` intentionally interacts with Flet components to display notifications.

---

### 🗄️ Repository Layer

**Location:** `data/`

Responsibilities:

- Database access
- CRUD operations
- Persistence logic

Guidelines:

- One repository per domain concern
- No UI logic
- No view imports
- Keep database operations isolated to repositories

---

### 📄 Models and Validators

**Locations:**

```text
models/
validators/
```

Responsibilities:

- Domain entities
- Validation rules
- Application data structures

Guidelines:

- Models represent application data
- Validators enforce correctness before storage
- Validate data before persisting whenever possible

---

## 🛠️ Development Guidelines

### Follow Existing Architecture

When implementing features:

```text
UI           → screens/
Business     → services/
Persistence  → data/
Validation   → validators/
Models       → models/
```

Avoid:

- Business logic inside screens
- Database access inside UI components
- Circular imports
- Global state

---

### Code Quality

Please:

- Use type hints where practical
- Write descriptive docstrings
- Keep functions focused and readable
- Reuse existing services and repositories where possible
- Follow existing naming conventions

---

## 🧩 Adding a New Screen

When creating a new view:

1. Create a file in `screens/`
2. Return an `ft.View`
3. Accept a `TypedPage` instance
4. Access repositories and services through `page`
5. Register navigation in `main.py`

Example:

```python
def my_view(page: TypedPage) -> ft.View: ...
```

---

## 🔔 Adding a New Service

Services should:

- Encapsulate business logic
- Avoid direct UI dependencies
- Be testable in isolation
- Use repositories for persistence
- Include type hints and docstrings

---

## 🧪 Writing Tests

Tests live inside:

```text
tests/
```

Please add tests when modifying:

- Services
- Validators
- Models
- Repository behaviour

When possible:

- Use small focused tests
- Test edge cases
- Test validation failures
- Keep tests deterministic

---

## 🌱 Suggested Workflow

Create a feature branch:

```bash
git checkout -b feature/my-feature
```

Commit with clear messages:

```bash
git commit -m "Add medication refill reminder logic"
```

Push your branch:

```bash
git push origin feature/my-feature
```

Open a Pull Request including:

- A clear description
- Screenshots (if UI changes)
- Relevant testing notes
- Architectural reasoning (if applicable)

---

## 🧹 Pull Request Checklist

Before submitting a Pull Request:

- [ ] Application runs successfully
- [ ] `uv run pytest` passes
- [ ] `uv run ruff check .` passes
- [ ] New functionality has been tested
- [ ] Type hints remain accurate
- [ ] No business logic has been added to UI views
- [ ] Existing architecture has been respected
- [ ] Documentation has been updated where necessary

---

## 🤝 Code of Conduct

Please be respectful, constructive, and collaborative.

Contributors of all experience levels are welcome.

---

## 📬 Need Help?

If you're unsure where to start, feel free to open an **Issue** or **Discussion** on GitHub.

Questions, ideas, bug reports, and first-time contributions are always welcome.

Happy coding! 🚀