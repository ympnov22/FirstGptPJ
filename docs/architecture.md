# Architecture (Initial)

> Implementer may choose a lightweight stack. Keep it simple and secure.

## Suggested Baseline
- Web framework: FastAPI or Flask / Express or similar
- Templates: Jinja2 / server-rendered HTML
- ORM: SQLAlchemy (or framework-native)
- DB: SQLite for local; PostgreSQL for deployment
- Auth: Session or token-based (session preferred for server-rendered)
- Password hashing: bcrypt (or equivalent)

## Structure (example)
src/
app/ # routes, views, auth
models/ # ORM models
db/ # session/engine
templates/ # HTML templates
static/ # css/js
tests/

markdown
コードをコピーする

## Config
- Use environment variables; provide `.env.example`
- Do not commit secrets