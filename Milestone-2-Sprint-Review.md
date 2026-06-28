# Milestone 2 Sprint Review
_June 28, 2026_

A review of what we accomplished during the Milestone 2 sprint.

## What we accomplished
- Back-end: a full REST API rather than just stubbed endpoints, with email authentication and sessions, the course catalog with search and filtering, course and section details, registration, drop, and swap, time-conflict detection, prerequisite and co-requisite checks, waitlists, course plans, degree progress, and admin management. It is backed by a seeded MySQL database.
- Front-end: the core screens from the wireframes (login, dashboard, course registration, and timetable) built in React and connected to the back-end APIs.
- Integration: front-end and back-end brought together in the monorepo on main, using a pull-request workflow.

## More progress than expected
We got further than planned for this milestone. The back-end went well beyond the requirement of stubbed endpoints to a working, tested API, and the front-end was wired to the real back-end instead of staying on mock data alone.

## Changes and resolutions
- We changed some of the wireframes as we built. The course registration and cart flow moved to CRN-based registration, and the course detail and timetable interactions were adjusted to match the implemented data model (CRN, co-requisites, and conflict detection). We updated the designs to fit how the data actually works.
- Decisions made during the sprint: CRN as the primary key for course sections, email as the login identifier, and a normalized account model that keeps administrators out of the student table.

## Status
On track for the Milestone 2 submission, with the core workflow functional end to end.
