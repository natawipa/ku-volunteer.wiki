# Sprint 3 Retrospective
**Sprint Duration:** 18/09/2025 – 05/10/2025  

---

## 1. Sprint Overview

**Sprint Goal:**  
Implement core activity management features, enabling students to view activities and organizers to manage them. Ensure smooth communication between frontend and backend for proper data flow.

**Summary of Achievements:**  
The team successfully implemented the Activity model with backend APIs, allowing organizations to create and edit activities. Students can view activity details with statuses (open, full, closed). Initial frontend pages for the home page, user profile, and admin dashboard were developed. Backend APIs were successfully connected to frontend components, and merge conflicts were resolved effectively.

---

## 2. What Went Well
- Implemented the **Activity model** and backend API endpoints.  
- Organizations can **create and edit activities** under the same organization name.  
- Students can **view all activities** with statuses: open, full, and closed.  
- Developed **new activity page**, handling cancel/delete confirmation properly.  
- Implemented **home page** and **profile page**.  
- Team collaboration on merge conflicts was handled well, thanks to **Swischya**.  

---

## 3. What Can Be Improved
- Improve **frontend-backend communication** for smoother integration.  
- **Yatichapat:** Communicate proactively when facing issues, provide frequent progress updates, use Docker, and test builds before pushing code.  
- Team members should continue improving **Git skills** and conflict resolution practices.  
- Ensure clearer **task ownership and documentation** for APIs and frontend components.

---

## 4. Action Items for Next Sprint

| No. | Action Item | Responsible | Expected Outcome |
|-----|--------------|--------------|------------------|
| 1 | Implement search and filter functionality for activities | Yatichapat | Students can easily find relevant activities |
| 2 | Allow students to apply for activities | Natawipa & Swischya | Application data is stored and tracked correctly |
| 3 | Enable organizers to view applications for their activities | Swischya | Organizers can manage applications efficiently |
| 4 | Allow organizers to approve or reject applications | Supidcha | Approval status updates are reflected correctly |
| 5 | Enable admin to view all activities and applications | Yatichapat | Admin dashboard shows complete activity and application data |
| 6 | Implement admin override functionality (approval/rejection) | Yatichapat | Admin can manage application statuses as needed |

---

## 5. Individual Progress Report

| Member | Key Contributions | Items for Approval or Review | Next Sprint Focus |
|---------|------------------|------------------------------|-------------------|
| Supidcha | Implemented **Activity model** and backend API endpoints; supported activity creation/editing | API integration with frontend | Implement organizer application management |
| Swischya | Developed **new activity page**, handled cancel/delete confirmation, implemented create event functionality, and displayed created events on homepage | Frontend activity pages | Implement student application process |
| Yatichapat | Developed **home page**, **user profile**, partial **admin dashboard** (approval/delete frontend), implemented logout | Frontend pages and admin dashboard | Complete admin dashboard; search/filter activities; admin override functionality |
| Natawipa | Fetched and displayed user data in profile, created **Django admin** for easier backend management, resolved build and login errors, refactored code | Profile API and admin setup | Connect student applications to backend; role-based API protection |

---

## 6. Team Acknowledgements
> Appreciation to **Swischya** for efficiently resolving merge conflicts and implementing key frontend activity features.  
> Thanks to **Supidcha** and **Natawipa** for backend support and linking APIs to frontend.  
> Recognition to **Yatichapat** for developing the home page, user profile, and initial admin dashboard.  
> Thanks to **Natawipa** for resolving build errors, handling login issues, and performing code refactoring.

---

## 7. Constructive Feedback
> - **Yatichapat:** Communicate proactively when encountering issues, provide frequent progress updates, use Docker, and test builds before pushing code.  
> - **Swischya:** Maintain consistent progress and ensuring timely task updates. 
> - All team members: Continue improving Git workflow and conflict resolution practices.  
> - Improve frontend-backend coordination to prevent delays and integration issues.  
> - Document APIs clearly to facilitate frontend development.

---

## 8. Lessons Learned
- Strong communication between frontend and backend teams prevents integration issues.  
- Early testing of APIs with frontend components reduces bugs.  
- Resolving merge conflicts promptly ensures smoother collaboration across the team.  
- Proper task documentation and clear ownership improve productivity and reduce misunderstandings.
