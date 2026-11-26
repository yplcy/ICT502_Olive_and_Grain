# ICT502_Olive_and_Grain
## Olive & Grain — Home Pantry Inventory Tracker

An individual programming project for **ICT502: Computer Programming (Assessment 3)** built with Python, Django, HTML/CSS, and SQLite in Google Colab.

### Overview
Olive & Grain helps shared households track pantry items, minimum stock thresholds, and expiry dates in one place, with alerts for low-stock, out-of-stock, soon-to-expire, and expired items.

### Key Features
- Guest preview mode, user registration, login, and profile editing (`TC03`)
- Dashboard summary cards, keyword search, category filtering, and sorting
- Add, edit, and delete workflows with form validation and confirmation modals
- Stock level and expiry date status indicators
- Persistent storage in SQLite (`db.sqlite3`) across server restarts

### Tech Stack
- **Backend & Framework:** Python, Django (MVT architecture, ORM)
- **Database:** SQLite (`db.sqlite3`)
- **Frontend:** HTML, CSS (light & dark theme support)
- **Environment:** Google Colab, Google Chrome

### Running the App in Google Colab
1. Open the notebook (`ICT502 - A3 -Home Pantry Inventory Tracker - SM20260782.ipynb`) in Google Colab.
2. Run the setup, models, migrations, seed data, forms, views, templates, and URL routing cells in order.
3. Start the Django development server cell and open the generated app URL in Google Chrome.
