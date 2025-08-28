# 🌸 GitHub Guideline
*A simple, friendly guide for how we work together on both frontend & backend.*

---

## 1. Branch Naming

**Pattern**
`<type>/<area>/<ISSUE-ID>-<short-description>`



**Types**
- `feature` – new functionality  
- `fix` – bug fix  
- `hotfix` – urgent fix for production  
- `docs` – documentation only  
- `style` – small style/UI tweaks (frontend only)  
- `test` – tests only  
- `chore` – housekeeping (deps, configs, setup)  

**Area (where?)**
- `frontend` – anything in UI / React / templates  
- `backend` – APIs, models, database logic  

**Examples**

`feature/frontend/KU-12-login-form`

`bugfix/backend/KU-15-auth-timeout`

`hotfix/backend/KU-20-docker-fix`

`chore/frontend/KU-25-update-dependencies`

`docs/frontend/KU-30-readme-update`

`test/backend/KU-35-user-service-tests`

---

## 2. Commit Messages

**Format**
`<type>(area): <short summary>`

**Examples**
feature(frontend): add login form
fix(backend): handle expired refresh token
docs(frontend): update setup instructions
test(backend): add tests for vote API

**Tips**
- Present tense → “add”, not “added”  
- Keep short (under 70 chars)  
- Commit often, but each commit should be meaningful  

---

## 3. Pull Requests (PRs)

**Title**  
Short & clear → e.g. `Add login page UI`, `Fix backend auth bug`  

**Checklist**
- [ ] Linked the issue  
- [ ] Explained what changed (1–2 sentences)  
- [ ] Screenshots for frontend changes  
- [ ] Postman/cURL example for backend changes  
- [ ] Tests updated if needed  
- [ ] CI green (build/tests pass)  

**Rules**
- Keep PRs small (easy to review)  
- Always ask at least 1 teammate to review  
- Don’t merge if CI/tests fail  

---

## 4. Code Reviews 👀
- Be kind, explain why (not just “change this”)  
- **Frontend** → check design matches UX, responsive, accessible  
- **Backend** → check logic, security, error handling  
- Approve only if it works & makes sense  

---

## 5. Tasks & Tracking
- Every piece of work = a GitHub Issue  
- Assign it to yourself when working  
- Add labels → `frontend`, `backend`, `bug`, `feature`  
- Use the Project board: Backlog → In Progress → Review → Done  

---

## 6. Main Branch Rules 🛡️
- Never push directly to `main`  
- Always create a branch + PR  
- `main` should always be stable  

---

## 7. Sprint Planning (Optional but Helpful)
- Define sprint goal (e.g. *“finish login + signup flow”*)  
- Add tasks → assign owners  
- End with retro → what went well, what to improve  

---

## 8. TL;DR (Cheat Sheet)
- **Branch** → `feature/frontend/login-page` or `fix/backend/auth-bug`  
- **Commit** → `fix(backend): correct checkout total`  
- **PR** → small + clear + ask for review  
- **Frontend PRs** → screenshots included  
- **Backend PRs** → example API call included  
- **Never push to main**  
- **Track work** → Issues + Project board  

