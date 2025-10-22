# Development Workflow Guide

*A concise guide outlining how the team collaborates on frontend and backend development.*

---

## 1. Branch Naming

**Pattern:**
`<type>/<area>/<ISSUE-ID>-<short-description>`

**Types:**
- `feature` – New functionality  
- `fix` – Bug fix  
- `hotfix` – Urgent fix for production  
- `docs` – Documentation only  
- `style` – Minor style/UI adjustments (frontend only)  
- `test` – Tests only  
- `chore` – Housekeeping (dependencies, configuration, setup)  
- `refactor` – Code restructuring or improvement without changing functionality

**Area (location of work):**  
- `frontend` – UI, React components, templates  
- `backend` – APIs, models, database logic  
- `frontend-backend` – tasks involving both frontend and backend integration

**Examples:**
`feature/frontend/KU-12-login-form`

`fix/backend/KU-15-auth-timeout`

`hotfix/backend/KU-20-docker-fix`

`chore/frontend/KU-25-update-dependencies`

`docs/frontend/KU-30-readme-update`

`test/backend/KU-35-user-service-tests`

---

## 2. Commit Messages

**Format:**  
`<type>(area): <short summary>`

**Examples:**  
`feature(frontend): add login form`

`fix(backend): handle expired refresh token`

`docs(frontend): update setup instructions`

`test(backend): add tests for vote API`

**Best Practices:**  
- Use present tense (e.g., “add”, not “added”)  
- Keep messages concise (under 70 characters)  
- Commit frequently, but ensure each commit represents a meaningful change  

---

## 3. Pull Requests (PRs)

**Title:**  
- Short and descriptive, e.g., `Add login page UI`, `Fix backend authentication bug`  

**Checklist:**  
- [ ] Linked to the relevant issue  
- [ ] Description of changes (1–2 sentences)  
- [ ] Include screenshots for frontend changes  
- [ ] Provide API examples (Postman/cURL) for backend changes  
- [ ] Update tests as necessary  
- [ ] CI builds/tests pass  

**Rules:**  
- Keep PRs small for easier review  
- Request review from at least one teammate  
- Do not merge if CI/tests fail  

---

## 4. Code Reviews

- Provide constructive feedback with explanations  
- **Frontend:** Verify design matches UX, responsive behavior, and accessibility  
- **Backend:** Verify logic, security, error handling, and code clarity  
- Approve changes only if the code functions correctly and meets requirements  

---

## 5. Tasks & Tracking

- Each task should have a corresponding GitHub Issue  
- Assign issues to yourself when working on them  
- Use labels such as `frontend`, `backend`, `bug`, `feature`  
- Track progress on the Project board: Backlog → In Progress → Review → Done  

---

## 6. Main Branch Rules

- Do not push directly to the `main` branch  
- Always create a separate branch and submit a PR  
- `main` must remain stable at all times  

---

## 7. Sprint Planning (Optional but Recommended)

- Define a clear sprint goal (e.g., *“Complete login and signup flow”*)  
- Break down work into tasks and assign owners  
- Conduct sprint retrospectives to review: what went well, what can be improved  

---

## 8. Quick Reference

- **Branch Naming:** `feature/frontend/login-page` or `fix/backend/auth-bug`  
- **Commit Message:** `fix(backend): correct checkout total`  
- **Pull Request:** Keep small, descriptive, and request review  
- **Frontend PRs:** Include screenshots  
- **Backend PRs:** Include example API calls  
- **Main Branch:** Never push directly  
- **Task Tracking:** Use Issues and Project board