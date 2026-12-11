# TutorCircle

**American University of Bahrain (AUBH) — Group 9**  
SWEN 360: Software Design and Engineering  
SWEN 360L: Software Design and Engineering Laboratory

TutorCircle is a browser-based peer tutoring and collaborative study platform designed for AUBH students. It brings tutoring groups, tutor availability, session requests and academic support into one place.

## Team Members

- Maryam AlBastaki
- Bassem Mahmood
- Fatema Akbar
- Elias Shahab AlSaie
- Helena Azuela

## Project Status

The project progressed from requirements and wireframes to detailed design, core implementation, enhancement and testing. The current repository contains a working browser-based prototype, not a deployed university service.

## Features

### Students

- Register and log in using demo AUBH-format accounts.
- Browse and filter tutoring groups, view details and join groups with available capacity.
- Access joined groups and group chats.
- Find tutors, view profiles and availability, submit tutoring requests and track their status.
- Complete the Student Needs Survey and receive course-based group recommendations.
- Submit support tickets and view status updates and admin notes.
- Edit profiles, apply to become a tutor and view application status.

### Tutors

- View courses, upcoming sessions and pending requests.
- Accept or decline tutoring requests.
- Manage availability and preferred session method.
- Create and edit tutoring groups, view and remove members, and send group messages.
- Update tutor profiles, courses and experience.

### Administrators

- Review, approve or reject tutor applications.
- Review support tickets, add notes and update statuses.
- Manage tutoring groups, members and group closure.
- Access group chats for moderation.
- Manage user roles and deactivate accounts.

## Technology and Architecture

- HTML, CSS and vanilla JavaScript (ES modules).
- Layered architecture: presentation, business logic and data access.
- Repository pattern for data access.
- Observer pattern through EventBus for interface updates.
- Browser localStorage for application data.
- sessionStorage for tab-specific login sessions.
- Node.js static development server, with Python as an alternative.
- No external npm dependencies or build step.

## Getting Started

### Requirements

- Node.js 18 or newer, or Python 3 for serving the website.
- A modern web browser.

Clone the repository:

```bash
git clone https://github.com/Meowpowser/TutorCircle.git
cd TutorCircle/prototype
npm start
```

Alternatively, [download the ZIP](https://github.com/Meowpowser/TutorCircle/archive/refs/heads/main.zip), extract it, open a terminal in `prototype/` and run `npm start`.

Open **http://localhost:5173**.

Press `Ctrl+C` in the terminal to stop the server.

If Node.js is unavailable, run the following command from the `prototype/` folder:

```bash
python -m http.server 5173
```

Use `python3` instead of `python` if required by your system.

Do not open `index.html` directly using `file://`. No `npm install` is required.

## Demo Accounts

These credentials are for the local demonstration only. Do not use real university passwords.

| Role | Email | Demo Password |
|---|---|---|
| Student | `f2400229@aubh.edu.bh` | `Student123!` |
| Tutor | `f2400084@aubh.edu.bh` | `Tutor123!` |
| Admin | `admin@aubh.edu.bh` | `Admin123!` |

Choose the corresponding role tab on the login page.

To restore the original sample data, select **Reset demo data** on the login page. This clears local changes.

## Testing

From the `prototype/` folder, with Node.js installed:

```bash
node --test ./tests/*.test.js
npm run check
```

The implementation was verified with 27 passing automated tests and successful syntax/import checks for 40 JavaScript files.

Phase 3 also documents 64 manual functional and integration cases across authentication, student, tutor, admin and persistence workflows. External usability feedback is documented separately in the Phase 3 report.

## Repository Structure

```text
TutorCircle/
├── README.md
├── docs/
├── lab-phase-2/
└── prototype/
    ├── index.html
    ├── server.js
    ├── package.json
    ├── assets/
    ├── src/
    │   ├── app.js
    │   ├── presentation/
    │   ├── business/
    │   ├── data/
    │   └── core/
    ├── tests/
    ├── scripts/
    ├── docs/
    └── README.md
```

## Project Documentation

- [Project documentation](docs/)
- [Original user stories](docs/requirements/user-stories.md)
- [System diagrams](docs/diagrams/)
- [Wireframes](docs/wireframes/)
- [Sprint 2 documentation](docs/sprint-2/)
- [Lab Phase 2 documentation](lab-phase-2/)
- [Prototype setup and feature guide](prototype/README.md)
- [Implementation notes and design decisions](prototype/docs/IMPLEMENTATION-NOTES.md)

## Limitations and Future Work

TutorCircle is a demonstration prototype. AUBH single sign-on and password recovery are simulated. Role checks and password hashing are browser-side and do not provide production-level security.

Data persists locally and is shared between tabs of the same browser and origin, not across devices. Simultaneous joins across tabs are not protected by database transactions. Email and push notifications are not implemented.

Future work includes university authentication, server-side authorization, a shared database, reliable multi-user synchronization and broader browser and accessibility testing.
