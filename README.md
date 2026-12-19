# TalentPulse · Plataforma de Gestión del Talento, Evaluaciones 360° y OKRs

![Backend](https://img.shields.io/badge/Backend-Django_5_&_DRF-092E20?style=for-the-badge&logo=django)
![Frontend](https://img.shields.io/badge/Frontend-React_18_&_Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![DevOps](https://img.shields.io/badge/Deployment-Docker_&_Render-2496ED?style=for-the-badge&logo=docker)

**Demo en producción:** [https://talentpulse-frontend-9p4e.onrender.com/](https://talentpulse-frontend-9p4e.onrender.com/)

---

## Qué resuelve TalentPulse

**TalentPulse** es una aplicación web Full Stack diseñada para centralizar el seguimiento de objetivos estratégicos (**OKRs**), las **evaluaciones de desempeño 360°** y el **feedback continuo** dentro de equipos y organizaciones, sustituyendo hojas de cálculo desconectadas por paneles interactivos diferenciados por rol (**RBAC**).

### Funcionalidades clave

- **Gestión de OKRs en tiempo real:** recálculo automático de progreso en el ORM de Django (`OKRGoal.calculate_progress()`) y estados dinámicos (`IN_PROGRESS`, `COMPLETED`, `AT_RISK`).
- **Evaluaciones 360°:** valoración ponderada de competencias y feedback cualitativo.
- **Control de acceso por roles (RBAC):** vistas, permisos y analítica diferenciada para `ADMIN`, `MANAGER` y `EMPLOYEE`.
- **Analítica consolidada:** consultas optimizadas con `Count` y `Avg` en Django ORM para cuadros de mando por departamento.

---

## Arquitectura

```
├── backend/              # API REST con Django 5 & Django REST Framework
│   ├── authentication/   # CustomUser y permisos RBAC
│   ├── okrs/             # Objetivos, Key Results y recálculo automático
│   ├── reviews/          # Evaluaciones 360° y muro de feedback
│   ├── analytics/        # Métricas y agregaciones por rol
│   └── populate_db.py    # Datos iniciales de demostración
├── frontend/             # SPA React 18 + Vite + AuthContext + Axios
├── deployment/           # Dockerfile, docker-compose.yml y render.yaml
└── docs/                 # Memoria técnica detallada
```

---

## Demo rápida (acceso en 1 clic en la pantalla de login)

| Rol | Usuario | Contraseña | Alcance |
| :--- | :--- | :--- | :--- |
| **Administrador / CTO** | `admin` | `admin123` | Gestión de usuarios, roles RBAC, departamentos y analítica global |
| **Manager / Supervisor** | `manager_marta` | `manager123` | Supervisión de equipo, asignación de OKRs y evaluaciones 360° |
| **Empleado** | `carlos_dev` | `empleado123` | Actualización de Key Results, evaluaciones y feedback continuo |

---

## Instalación local y tests

```bash
git clone https://github.com/IrisChaConRomero/TalentPulse.git
cd TalentPulse

# Backend
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python populate_db.py
python manage.py test      # 11/11 tests automatizados
python manage.py runserver

# Frontend (en otra terminal)
cd frontend
npm install
npm run dev
```
