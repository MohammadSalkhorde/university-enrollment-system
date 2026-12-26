<div align="center">

<img src="./banner.svg" alt="University Enrollment" width="100%">

![Python](https://img.shields.io/badge/Python-1e293b?style=for-the-badge) ![Django](https://img.shields.io/badge/Django-1e293b?style=for-the-badge) ![DRF](https://img.shields.io/badge/DRF-1e293b?style=for-the-badge) ![JWT](https://img.shields.io/badge/JWT-1e293b?style=for-the-badge) ![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=for-the-badge)

</div>

## Overview

Course registration for administrators, professors and students, with the academic rules enforced on the server.

## Features

- Three roles with separate panels and permissions
- Time-conflict, prerequisite, capacity, duplicate and credit-limit checks
- Course and prerequisite management
- Weekly schedule view and course drop
- Professor class lists

## Screenshots

<img src="./assets/demo.png" alt="University Enrollment screenshot" width="100%">

## Quick start

```bash
git clone https://github.com/MohammadSalkhorde/university-enrollment-system.git
cd university-enrollment-system
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
python manage.py test apps.students   # enrollment rules
```

---

<div align="center">

Built by [**Mohammad Salkhorde**](https://github.com/MohammadSalkhorde), Python Backend Developer

[LinkedIn](https://www.linkedin.com/in/mohammad-salkhorde/) | [Email](mailto:m.salkhorde444@gmail.com)

</div>
