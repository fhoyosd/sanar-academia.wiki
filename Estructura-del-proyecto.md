# Estructura del proyecto

La estructura principal del proyecto es la siguiente:

```text
sanar-academia/
│
├── app/
│   ├── models/
│   │   └── models.py
│   │
│   ├── routes/
│   │   ├── admin.py
│   │   ├── auth.py
│   │   └── main.py
│   │
│   ├── templates/
│   │   ├── admin/
│   │   ├── index.html
│   │   ├── layout.html
│   │   └── login.html
│   │
│   ├── __init__.py
│   └── config.py
│
├── instance/
│
├── .env
├── crear_admin.py
├── requirements.txt
└── run.py