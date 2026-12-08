# U-Linker: peer-to-peer university tutoring

A web platform where university students teach each other and pay with an internal token currency. Students book tutoring sessions, tutors earn tokens, and the database enforces every rule: who may tutor a subject, who can afford a session, who is banned and when a cancelled session is refunded.

Final project for the Databases course at Universidad Nacional de Colombia, built by a team of six.

**My part:** the database logic layer. I wrote the triggers, the stored procedures and functions they rely on, and the analytical views, and organised the SQL into separate scripts.

## Tech

| Layer | Technology |
|---|---|
| Database | MySQL 8 |
| Backend | Python 3, Flask, Flask-Login, mysql-connector-python (raw SQL, no ORM) |
| Frontend | Jinja2 templates, Bootstrap 5 |

## Data model

Ten tables. `usuario` is the parent of `estudiante` and `tutor`; `materia` has a self-reference for prerequisites; `movimiento_token` is an append-only audit log of every token movement.

| Table | Purpose |
|---|---|
| `usuario`, `estudiante`, `tutor` | Accounts, with role-specific data in 1:1 subtables |
| `materia`, `materia_aprobada_tutor` | Subjects, and the subjects each tutor passed with a grade of at least 4.0 |
| `servicio` | A tutoring offer priced in tokens |
| `reunion` | A booked session |
| `resena` | A 1–5 review of a tutor |
| `baneos` | Sanctions with a date range |
| `movimiento_token` | Audit log of token credits and debits |

## Business rules in the database

**Triggers**
- Reject a tutor for a subject they passed with a grade below 4.0.
- Reject a service from a tutor who is not approved for that subject, or who is banned.
- Reject a booking from a banned student or one without enough tokens.
- Refund the tokens when a session is cancelled more than 24 hours in advance.
- Recalculate a tutor's average rating after each review.

**Stored procedures and functions**
- `pr_agendar_tutoria` validates the student, books the session, moves the tokens from student to tutor and writes both movements to the audit log.
- `pr_asignar_datos_usuario` creates a user and student together and grants 15 starting tokens.
- Reporting procedures for pending sessions, available tutors, a tutor ranking and subjects with prerequisites.

**Analytical queries and views** cover joins, aggregation, correlated subqueries, CTEs and window functions (`DENSE_RANK`, `SUM OVER`), with views for student summaries, tutor performance, a general dashboard and the most requested subjects.

## Booking flow

```text
Student picks a service
└── pr_agendar_tutoria
    ├── fn_es_usuario_baneado          → reject if banned
    ├── fn_verificar_saldo_estudiante  → reject if not enough tokens
    ├── INSERT reunion ('Agendada')
    ├── student balance −price, tutor balance +price
    └── two rows in movimiento_token
After the session  → review → Trg_actualizar_calificacion_tutor
Cancelled > 24 h   → Trg_reserva_cancelada refunds the tokens
```

## Run it locally

```bash
# 1. Database (MySQL 8)
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql        # or seed_inflada.sql for a large dataset
mysql -u root -p < database/funciones.sql
mysql -u root -p < database/procedures.sql
mysql -u root -p < database/triggers.sql
mysql -u root -p < database/Views.sql

# 2. Backend
python -m venv venv
venv\Scripts\activate          # Windows; use source venv/bin/activate on Linux or macOS
pip install -r requirements.txt
cp .env.example .env           # then fill in your MySQL credentials
python -m backend.app        # run from the repository root
```

## What I would improve next

- Wrap `pr_agendar_tutoria` in an explicit transaction with row locking, so a failure halfway can never leave tokens half-transferred.
- Replace the denormalised `saldo_tokens` balance with a value derived from `movimiento_token`, or add a check that keeps both in sync.
