# NAVTRACOM Frontend

A responsive, role-aware frontend for the Naval Personnel Training & Certification Management System.

## Run locally

Open `index.html` in a modern browser, or serve the directory with any static web server.

## Backend connection

Set `window.__NAVTRACOM_API_URL__` before loading `app.js` to target a deployed API (defaults to `/api/v1`). The API adapter covers the published authentication, personnel, moderator, document and administrative endpoints and serves as the single integration boundary. `authenticateAndRedirect` maps backend-provided roles to the protected dashboard routes. The on-screen values are presentation-only fallback content; production should hydrate UI state from the backend endpoints specified in the PRD.

## Application pages

- `#/login` — secure sign-in page
- `#/register` — personnel registration page with validation
- `#/preview` — local-development role interface chooser shown after a successful sign-in
- `#/personnel/dashboard`, `#/personnel/courses`, `#/personnel/certificates`, `#/personnel/profile`
- `#/moderator/dashboard`, `#/moderator/courses`, `#/moderator/upload`, `#/moderator/trainees`
- `#/admin/dashboard`, `#/admin/personnel`, `#/admin/courses`, `#/admin/moderators`, `#/admin/certificates`, `#/admin/reports`, `#/admin/audit`, `#/admin/settings`

Every role has its own navigation and page views. Forms perform client-side validation and invoke only the documented REST API endpoints when a backend URL is configured.
