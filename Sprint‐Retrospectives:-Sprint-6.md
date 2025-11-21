# Sprint 6 Retrospective
**Sprint Duration:** 13/11/2025 – 26/11/2025

---

## 1. Sprint Overview

**Sprint Goal:**  
Strengthen system stability, security, and observability to prepare the platform for production deployment. Focus areas included monitoring tools, encrypted communication, automated testing, and UX improvements.

**Summary of Achievements:**  
The team successfully introduced an observability stack, improved frontend reliability, enhanced security with proper error tracking, and added utilities that support both organizers and admin workflows. These accomplishments significantly improved the platform’s readiness for long-term maintenance.

---

## 2. What Went Well

- Integrated **Sentry** for real-time error tracking, improving debugging efficiency.  
- Expanded frontend test suite, including **Cypress E2E tests**.  
- Added **Jest unit tests** to strengthen frontend logic validation.  
- Introduced **Grafana dashboards**, **Prometheus**, and **pgBrowser**, providing clear performance and system insights.  
- Replaced alert notifications with modern **modal dialogs**, enhancing overall UX.  
- Implemented **CSV export functionality** for applied students, improving organizer workflow.

---

## 3. What Can Be Improved

- Sentry error logs should be reviewed more regularly to ensure timely issue resolution.  
- Several Cypress E2E tests need clearer test data, better isolation, and improved reusability.  
- Grafana dashboards require consistent naming conventions and documentation.  
- Documentation for new tools—**Jest, Cypress, CSV utilities, Grafana**—needs to be expanded for new contributors.

---

## 4. Individual Progress Report

| Member | Key Contributions | Referenced / Borrowed Code | Items for Review |
|--------|------------------|-----------------------------|------------------|
| **Natawipa** | Configured **Sentry**, contributed to Cypress E2E tests | Django + Sentry integration guides | `sentry.edge.config.ts`, `sentry.server.config.ts` |
| **Swischya & Natawipa** | Implemented **modal dialogs** and extended **Cypress E2E** tests | Cypress docs | `Modal.tsx`, `cypress/` |
| **Supidcha** | Introduced **Grafana dashboards**, **Prometheus setup**, and **pgBrowser** | Grafana templates, Prometheus docs | `pgbouncer/`, `grafana/` |
| **Yatichapat** | Added **Jest tests** and improved frontend reliability | Jest official docs | Jest config + test files |

---

## 5. Team Acknowledgements

> Thank you, **Swischya**, for implementing the CSV export feature, building modals, and writing Cypress tests for the admin module.  
> Great work, **Natawipa**, on Sentry setup and Cypress tests for organizer and auth flows.  
> Excellent job, **Supidcha**, for introducing the complete monitoring stack—Grafana, Prometheus, and pgBrowser.  
> Appreciation to **Yatichapat** for creating Jest tests and strengthening overall frontend stability.

---

## 6. Constructive Feedback

> - **Swischya and Natawipa** Please take better care of your health. Working fast is good, but sleeping is important too.  
> - Work distribution needs improvement—everyone should receive tasks proportionate to their capacity.

---

## 7. Lessons Learned

- Too many tasks were assigned in this sprint, creating an unmanageable workload.  
- Late task assignments forced team members to work without proper rest.