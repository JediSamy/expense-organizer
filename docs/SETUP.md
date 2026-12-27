# Setup Guide (WSL Ubuntu)

Your machine right now (checked 2026-12-14): Ubuntu 26.04 on WSL2 with systemd, Python 3.14,
git (user.name set), an SSH key (`~/.ssh/id_ed25519`).
**Not installed yet:** `uv`, Docker, Node.js, GitHub CLI (`gh`), PostgreSQL client.

Install in this order. Run each block, read the "why", and check the result before moving on.

---

## 1. Base system packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl ca-certificates git postgresql-client gh
```
*Why:* `build-essential` compiles Python packages that have C parts. `postgresql-client` gives
you `psql` to inspect the database. `gh` is the GitHub CLI.

Check: `psql --version && gh --version`

## 2. GitHub

```bash
git config --global user.email          # should print your GitHub email; set it if empty:
# git config --global user.email "<your-github-email>"
git config --global init.defaultBranch main
gh auth login                           # GitHub.com → SSH → use existing ~/.ssh/id_ed25519 → browser login
ssh -T git@github.com                   # expect: "Hi <username>! You've successfully authenticated"
```

## 3. uv: Python version and virtual environment manager

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv --version
```
*Why uv instead of `python -m venv` + `pip`:* it is the current industry standard and 10–100×
faster. It writes a **lockfile** (`uv.lock`) so every machine and CI run installs exactly the same
versions, and it can install Python versions itself. The virtual environment it creates is just
a normal `.venv/` folder inside `backend/`. The idea is the same as `venv`, with less manual work.

| Old way | uv way |
|---|---|
| `python -m venv .venv && source .venv/bin/activate` | `uv sync` (creates `.venv` automatically) |
| `pip install django` + edit requirements.txt | `uv add django` (updates `pyproject.toml` + `uv.lock`) |
| `python manage.py ...` (with venv activated) | `uv run python manage.py ...` (or activate `.venv` as usual) |

## 4. Docker Engine (inside WSL)

Docker runs Postgres and Redis for us, so we never install them on the machine directly.

```bash
# Official Docker apt repository
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Run docker without sudo
sudo usermod -aG docker $USER
# Then close and reopen the WSL terminal (or run: newgrp docker)

docker run --rm hello-world
docker compose version
```
If `apt update` complains that Docker has no packages for your Ubuntu release yet, use Ubuntu's
own packages instead: `sudo apt install -y docker.io docker-compose-v2 docker-buildx`.
(Alternative: Docker Desktop on Windows with WSL integration enabled. It's easier, but more of it is hidden from you.)

*Concepts:* an **image** is a read-only template (`postgres:17`), a **container** is a running
instance of it, and a **volume** is storage that survives when the container is deleted.

## 5. Postgres + Redis via Docker Compose

The file `infra/compose.dev.yml` (already in the repo) defines both services. Copy the env template first:

```bash
cd ~/projects/Expense-Organizer
cp .env.example .env                       # then edit values if you like
docker compose -f infra/compose.dev.yml --env-file .env up -d
docker compose -f infra/compose.dev.yml ps # both should be "healthy"
psql "postgresql://expense:expense@localhost:5432/expense" -c "select version();"
docker exec -it expense-redis redis-cli ping   # → PONG
```

## 6. Node.js (needed from Phase 4, fine to install now)

```bash
# nvm = Node Version Manager (like uv, but for Node). Check https://github.com/nvm-sh/nvm for the latest version tag.
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install --lts
node -v && npm -v
```

## 7. Claude API access (optional, only from Phase 5)

> **You can skip this section for now.** Nothing in Phases 0–4 or 6 uses the API, and the app
> is built to run with `AI_ENABLED=False` (the default in `.env.example`). Decide at Phase 5
> whether to open a Console account. If you do, **set a monthly spend limit in the Console
> first** (Settings → Limits) so usage can never surprise you. See
> `docs/adr/0002-ai-optional-feature-flag-default-off.md`.

The app calls Claude through the official `anthropic` Python SDK. This is **separate from your
Claude Code login**. API usage is billed to a Claude Console account (platform.claude.com), not
to a claude.ai plan.

- **On your machine (recommended):** install Anthropic's `ant` CLI using the Linux command at
  https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart , then run
  `ant auth login` in your own terminal and approve in the browser. The SDK then works with no
  API key in your `.env`. Check with `ant models list`.
  - ⚠️ Claude Code keeps its own `/login`. If Claude Code ever warns that its login is expiring
    or has ended, run `/login` first, or it may switch to this Console sign-in, which bills the
    Console organization.
- **In CI / production:** create an API key in the Console and store it as a secret
  (`ANTHROPIC_API_KEY` in GitHub Actions secrets or the server's env). Never commit it.
- Never paste keys or login codes into a chat.

## 8. Editor

Install **VS Code** on Windows plus the **WSL** extension, then open the project from WSL with
`code .`. Recommended extensions: Python, Ruff, Docker, ESLint, Tailwind CSS IntelliSense.

---

## 9. Bootstrapping the backend (Phase 0, step 0.3)

```bash
cd ~/projects/Expense-Organizer
mkdir backend && cd backend
uv init --app --no-readme --python 3.14
rm -f main.py hello.py
uv add django djangorestframework "psycopg[binary]" django-environ
uv add --dev pytest pytest-django ruff pre-commit ipython
uv run django-admin startproject config .
uv run python manage.py check
```

## 10. Package map: what we add and when

Install packages **when the phase needs them** (`uv add <pkg>`), not all at once. That way you
know why each one exists.

| Phase | Backend packages (`uv add`) | Purpose |
|---|---|---|
| 0 | `django`, `djangorestframework`, `psycopg[binary]`, `django-environ` | Web framework, REST API, Postgres driver, env-based config |
| 0 (dev) | `pytest`, `pytest-django`, `ruff`, `pre-commit`, `ipython` | Tests, lint/format, git hooks, nicer shell |
| 1 | `djangorestframework-simplejwt`, `django-filter`, `drf-spectacular`, `django-cors-headers` | JWT auth, filtering, OpenAPI docs, CORS for the frontend |
| 1 (dev) | `factory-boy`, `pytest-cov`, `django-debug-toolbar`, `django-extensions` | Test data, coverage, query inspection, `shell_plus` |
| 2 | `openpyxl` | Read/write .xlsx |
| 3 | `celery[redis]`, `django-redis`, `django-celery-beat`, `flower` | Background jobs, cache, scheduler, monitoring UI |
| 5 | `anthropic`, `pydantic` | Claude API SDK, schema validation for LLM output |
| 6 | `google-auth`, `google-auth-oauthlib`, `google-api-python-client`, `cryptography` | Google sign-in, Sheets API, token encryption |
| 7 | `mcp` (stretch) | Model Context Protocol server |
| 9 | `gunicorn`, `sentry-sdk`, `whitenoise` | Production server, error tracking, static files |
| 9 (dev) | `bandit`, `pip-audit`, `locust`, `mypy`, `django-stubs` | SAST, vulnerable-dependency audit, load testing, typing |

| Phase | Frontend / mobile | Purpose |
|---|---|---|
| 4 | `npm create vite@latest frontend -- --template react-ts`, then `@tanstack/react-query`, `react-router`, `tailwindcss`, shadcn/ui, `openapi-typescript`, `openapi-fetch`, `recharts`, `zod`, `react-hook-form`, `vite-plugin-pwa`, `vitest` | Web app |
| 8 | `npx create-expo-app mobile`, `expo-secure-store`, `expo-notifications`, EAS CLI | Android app |

Tools used through GitHub Actions or Docker (no local install needed): gitleaks, trivy, CodeQL, OWASP ZAP.
