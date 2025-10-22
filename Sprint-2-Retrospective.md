# Sprint 2 Retrospective
**Sprint Duration:** 08/09/2025 – 17/09/2025  

---

## 1. Sprint Overview

**Sprint Goal:**  
Develop core user-facing pages and implement authentication mechanisms to provide secure login and personalized user experiences.

**Summary of Achievements:**  
The team successfully implemented JWT-based authentication, developed the homepage, login page, and profile page, and configured Google OAuth with email fallback. Frontend forms for login and signup were built with input validation. This sprint established the foundation for connecting frontend components with backend APIs and securing access based on user roles.

---

## 2. What Went Well
- Implemented the **User model** with JWT-based authentication.  
- Created the **Login Page** with login and signup forms including input validation.  
- Developed the **Homepage** and **Profile Page**.  
- Successfully configured **Google OAuth with email fallback**.  

---

## 3. What Can Be Improved
- Improve the **efficiency of project setup** and configuration.  
- Enhance **OAuth implementation** for reliability and maintainability.  
- Write **clearer and more detailed task requirements**.  
- Review and standardize **page linking and naming conventions** for better consistency.  

---

## 4. Action Items for Next Sprint

| No. | Action Item | Responsible | Expected Outcome |
|-----|--------------|--------------|------------------|
| 1 | Connect backend APIs with frontend components | Natawipa & Supidcha | Frontend communicates effectively with backend endpoints |
| 2 | Implement the Admin Dashboard | Yatichapat | Initial admin interface ready for testing and review |
| 3 | Protect APIs based on user roles | Natawipa | Secure role-based access control implemented |

---

## 5. Individual Progress Report

| Member | Key Contributions | Referenced or Borrowed Code | Items for Approval or Review | Next Sprint Focus |
|---------|------------------|------------------------------|------------------------------|-------------------|
| Natawipa | Implemented **JWT-based authentication** and configured backend API endpoints | Based on Django authentication examples | `auth.py`, `jwt_utils.py` | Connect backend APIs with frontend; implement role-based protection; provide documentation for frontend use |
| Supidcha | Developed the **Homepage** | Referred to Next.js page templates | `pages/index.tsx` | Connect frontend with backend endpoints |
| Swischya | Developed the **Login Page** with form validation | Referred to Tailwind forms and Next.js examples | `pages/login.tsx`, `components/LoginForm.tsx` | Connect login form to backend API |
| Yatichapat | Developed the **Profile Page** and initial page linking | Used Tailwind UI and Figma wireframes | `pages/profile.tsx`, `components/ProfileCard.tsx` | Implement Admin Dashboard; review and improve page linking and naming conventions |

---

## 6. Team Acknowledgements
> Appreciation to **Natawipa** for implementing JWT authentication and securing backend endpoints.  
> Thanks to **Supidcha** for completing the Homepage ahead of schedule.  
> Recognition to **Swischya** for developing the Login Page with form validation.  
> Acknowledgement to **Yatichapat** for completing the Profile Page.

---

## 7. Constructive Feedback
> - **Yatichapat:** Please review and standardize page linking and naming conventions, and try to use mock JSON data instead of hardcoding data directly into HTML.  
> - **Natawipa:** Provide documentation or guides for frontend team to use backend APIs and improve PR writing.

---

## 8. Lessons Learned
- Implementing authentication early establishes a secure foundation for future development.  
- Clear task definitions and consistent page naming conventions improve coordination between frontend and backend teams.  
- Early frontend form validation reduces bugs and enhances user experience.  
