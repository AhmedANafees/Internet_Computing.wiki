# Milestone 2 Planning: Assignments and Priorities
_June 23, 2026_

Planning notes for the Milestone 2 sprint: what we are prioritizing and who is working on what.

## Priorities
In rough order, Must have items first:
1. Authentication flow and protected routes (US-01, US-25).
2. Course catalog search and multi-filter (US-02, US-03, US-20).
3. Course and section details (US-04, US-15).
4. Registration workflow: cart, register, drop, and swap (US-07, US-08).
5. Timetable and conflict detection (US-06, US-16, US-18).
6. Admin management of courses, sections, and terms (US-13, US-14).

Could have items deferred to a later milestone: Rate My Professor (US-23), export and print (US-21), customizable columns (US-24), and a mobile responsive audit (US-12).

## Assignments
- Nick Kunde-Lenny: back-end server, services, database schema, authentication, and registration logic.
- Matthew Kondratowicz: back-end controllers and routing.
- Ahmed Nafees: front-end integration plus the timetable, dashboard, sidebar, and course registration screens.
- Alex Near: front-end login and course registration views.
- Ryan Chisholm: front-end dashboard and timetable pages.
- Naram Yashooa: front-end course summary card component.
- Ayush Gogne, Isabel Katai, and Manha Malik: front-end UI and UX design.

## Decisions
- The repository is a monorepo with backend and frontend folders.
- Mock data is acceptable for the front-end this milestone; the back-end serves real seeded data.
- Course sections are identified by their CRN, and login uses email.
