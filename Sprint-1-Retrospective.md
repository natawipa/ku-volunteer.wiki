# Sprint 1 Retrospective
**Sprint Duration:** 28/08/2025 – 07/09/2025  

---

## 1. Sprint Overview

**Sprint Goal:**  
Establish the core development environment, project structure, and design foundation to enable efficient feature development in subsequent sprints.

**Summary of Achievements:**  
The team successfully set up the main development infrastructure, configured essential tools, and aligned on the initial design direction. Early collaboration between backend, frontend, and design members provided a strong technical and creative foundation for future implementation work.

---

## 2. What Went Well
- Successfully set up the main tools: **Django**, **Next.js**, **Docker**, **CI/CD**, and **linting configurations**.  
- All setup and design tasks were completed on schedule.  
- Received early and constructive feedback from **UI mockups** and **UX wireframes**, allowing for early alignment on design standards.  

---

## 3. What Can Be Improved
- The **handoff between design and development** should include clearer documentation and component naming conventions.  
- **Task requirements** need to be more detailed to avoid ambiguity during setup and integration.  
- **Progress reporting** to stakeholders should be improved through structured updates or a sprint summary dashboard.  

---

## 4. Action Items for Next Sprint

| No. | Action Item | Responsible | Expected Outcome |
|-----|--------------|--------------|------------------|
| 1 | Implement Google login with email backup option | Supidcha | Users can log in via Google or email |
| 2 | Define and implement user roles (Student, Organizer, Staff) | Natawipa | Role-based access control applied across the system |
| 3 | Secure backend APIs according to user roles | Natawipa | Prevent unauthorized access to API endpoints |
| 4 | Develop frontend login and signup forms with input validation | Swischya | Functional and validated authentication forms |
| 5 | Create an initial version of the staff admin dashboard | Yatichapat | Basic interface ready for early review and feedback |

---

## 5. Individual Progress Report

| Member | Key Contributions | Referenced or Borrowed Code | Items for Approval or Review | Next Sprint Focus |
|---------|------------------|------------------------------|------------------------------|-------------------|
| Natawipa | Set up **Docker environment**, configured **CI/CD pipelines**, and applied **linting setup** | Based on GitHub Actions examples from Django documentation | `docker-compose.yml`, `.github/workflows/ci.yml`, `.flake8` | Implement backend authentication and user role management |
| Supidcha | Initialized **Django** and **Next.js** projects and verified base connectivity between environments | Referred to Next.js and Django setup documentation | `manage.py`, `next.config.js` | Integrate authentication API with frontend structure |
| Swischya & Yatichapat | Designed and refined **UI mockups** and **UX wireframes** for key pages | Used layout inspiration from Tailwind UI dashboard templates | `mockup-design.fig`, `wireframe.fig` | Support frontend development during component implementation |

---

## 6. Team Acknowledgements
> Appreciation to **Swischya and Yatichapat** for completing the design handoff early, allowing the team to prepare for frontend integration ahead of schedule.  
> Recognition to **Natawipa** for successfully setting up Docker, CI/CD, and linting configurations, ensuring a consistent and reliable development environment.  
> Thanks to **Supidcha** for initializing both the backend and frontend projects, establishing a solid foundation for future development.

---

## 7. Constructive Feedback
> All team members should improve their understanding of **Docker** and **containerization concepts** to enhance development consistency and deployment efficiency.

---

## 8. Lessons Learned
- Early setup of CI/CD and linting improves workflow consistency and code quality.  
- Clear communication during setup prevents misalignment between backend and frontend environments.  
- Having finalized mockups early helps streamline frontend development in the next sprint.  
