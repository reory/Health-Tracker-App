# 🏥 Health Tracker App

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Platform](https://img.shields.io/badge/Platform-Flet-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Last Commit](https://img.shields.io/github/last-commit/reory/Health-Tracker-App?cacheSeconds=60)
![Repo Size](https://img.shields.io/github/repo-size/reory/Health-Tracker-App?cacheSeconds=60)

A modern, modular health‑tracking application built with Python and Flet.  
It’s designed to manage medications, reminders, schedules, appointments, and user health data.  
The architecture follows a clean separation of concerns with repositories, validators, services, and a background scheduler.

---

## 📑 Table of Contents

- [Why Was This Built](#-why-was-this-built)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Architecture Overview](#-ui-layer-flet-views)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Run The App](#-run-the-app)
- [Testing](#run-the-the-test-suite)
- [Roadmap Features](#️-roadmap-features)
- [Contributions](#-contributions)
- [Author](#-author--roy-peters)

---

## 🧠 Why Was This Built?

### 🕵🏼 The Problem

Managing medications, appointments, and daily health
routines can become difficult when information is spread
across calendars, notebooks, spreadsheets, and reminder apps.

Missed doses and forgotten appointments can have
serious consequences.

### ✅ The Solution

Health Tracker provides a single desktop application
for managing medications, schedules, appointments,
reminders, and health records.

The application combines automated reminders,
data validation, and analytics to help users stay
organized and informed.

---

## ⭐ Features

### 💊 Medication Management
- Add, edit, and view medications  
- Dosage tracking  
- Notes and status indicators  

### ⏰ Scheduling and Reminders
- Daily and weekly schedules  
- Custom reminder offsets  
- Automated reminder event generation  
- Background scheduler thread  
- UI notifications via Flet’s SnackBars  

### 📅 Appointments
- Create and manage appointments  
- Notes, location, date, and time  

### 📈 Intake Logs
- Track when medication was taken  
- Validation to ensure data integrity  

### 👤 User Profile
- Basic user information  
- Editable profile screen  

### ⚙️ Settings
- Toggle notifications  
- App preferences  

---

## 📸 Screenshots

<details>
	<summary></summary>

## Dashboard
![Dashboard](screenshots/dashboard.png)

## Appointments
![Appointments](screenshots/appointments_screen.png)

## Add Appointment
![Add Appointment](screenshots/add_appointment_screen.png)

## Edit Appointment
![Edit Appointment](screenshots/edit_appointment_screen.png)

## Medications
![Medications](screenshots/edit_medication_screen.png)

## Schedules
![Schedules](screenshots/edit_schedulescreen.png)

## Settings
![Settings](screenshots/settings_screen.png)

## Dark Mode
![Dark Mode](screenshots/settingsdarkmode.png)

## User Profile
![User Profile](screenshots/userprofilescreenupdated.png)

## Analytics Dashboard
![Analytics Dashboard](screenshots/analyticsdashboard.png)

</details>

---

## 🏗️ Architecture Overview

<details>
	<summary>click here</summary>

The project is structured into clear, maintainable layers.

## 🎨 UI Layer (Flet Views)
- Screens for medications, appointments, schedules, dashboard, settings, and more  

## 📦 TypedPage
- A custom subclass of `ft.Page` that acts as a dependency container  

## 🗄 Repositories
- Handle all database interactions  

## 🛡 Validators
- Ensure data integrity before saving  

## 🔧 Services
- Business logic for schedules, reminders, notifications, and intake logs  

## 🧮 ScheduleEngine
- Expands schedules into actual datetime events  

## 🕒 SchedulerService
- Background thread that checks for due reminders every minute

</details>

---

## 📂 Project Structure

<details>
	<summary>click here</summary>

```plaintext
health_app/
│
├── data/
├── models/
├── screens/
├── services/
├── validators/
├── ui_types/
├── main.py
└── README.md
```

</details>

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/reory/Health-Tracker-App.git
cd Health_Tracker_App
```

### Install UV

```bash
pip install uv
```

### Create the environment and install dependencies

```bash
uv sync
```

### Activate the virtual environment

```bash
# windows
.venv\Scripts\activate

# mac/linux
source .venv/bin/activate
```

---

## 🧑🏽‍💻 Run the App

```bash
uv run python main.py
```

---

## 🧪 Run the the Test Suite

```bash
uv run pytest
```

---

## 🛣️ Roadmap Features

- [ ] Realistic Demo Data Generation (Faker)
- [ ] Add theme customisation (colour palettes)
- [ ] Add charts for intake history
- [ ] Add Analytics Integration: Utilizing Matplotlib and Numpy
- [ ] Add data export/import (JSON or CSV) 
- [ ] Add medication refill reminders  
- [ ] Add multi‑user profiles
- [ ] Add cloud sync or optional online backup

---

## 🤝 Contributions

Contributions are welcome as always.

---

## 👤 Author — Roy Peters
Enjoy architecting clean, maintainable Python applications with clarity and purpose for everyone. [Click here for contact details 😁](https://www.linkedin.com/in/roy-p-74980b382/)

