## Featured project: VetFleet, a fleet booking and trip management system

A web app for booking university vehicles and managing trips at a university faculty in Thailand. I built it with a 3-person team; I worked on the **backend, database, auth, and deployment** (Sep–Dec 2026).

> The source code is private because this is a client project. I'm happy to walk through it on request.

**Stack:** Next.js (App Router) · TypeScript · PostgreSQL / Supabase (Auth, Storage, Row Level Security) · Zod · Docker · GitHub Actions

### What it does

- **Users** book vehicles and track their trips on a personal calendar.
- **Admins** review bookings and assign vehicles and drivers.
- **Executive approvers** approve or acknowledge trips, one at a time or the whole queue at once.
- **Drivers** see their assigned trips and check in and out from their phone, with mileage photos as evidence.

### What I built

- **Backend structure:** split the app into separate frontend, controller, and server-only layers, with API routes, server services, and request validation.
- **Auth and accounts:** university single sign-on (OAuth code exchange bound to a state check), a hardened session cookie, security headers, login rate limiting, and admin account invitations through copyable invite links.
- **Database:** PostgreSQL schema and reviewed migrations, deny-by-default Row Level Security, check-in and check-out windows, overdue returns, and stable error codes for busy or unavailable vehicles.
- **Booking workflow:** availability search, driver assignment, approval rules, notifications, reminders for vehicle service and insurance renewal, and calendar export.
- **Reports:** booking history and vehicle usage exports as CSV, JSON, and Excel.
- **Deployment:** the app as a Docker container next to a pinned, self-hosted Supabase stack, with an operator CLI, a local installer, and a deployment guide in Thai.
- **Quality:** SQL database tests, end-to-end tests, a CI job that rebuilds the database from migrations and runs those tests, and backend logs that record a likely cause and fix for each failure.
