# Final Sprint Review
_July 26, 2026_

A review of the final sprint against the plan set on July 19, and assignment of the work still outstanding before submission.

## What we accomplished
Two of the board items carried into this sprint were finished, verified against their acceptance criteria, and closed:
- Auth flow and protected route prompts (US-01, issue #4).
- Timetable conflict detection (US-06, US-16, US-18, issue #9).

Admin course and term management (US-13, US-14) also moved forward, through the admin conflict resolution pull request and the course search and registration branch. Its issue, #7, had already been closed on June 29, so this sprint's admin work is visible in the pull requests rather than on the board. The board card is still sitting in the In Progress column and should be moved before the final snapshot is taken.

Issue #16 (eligibility and availability filtering, US-17 and US-19) was also closed during this sprint, but it was closed as out of scope rather than delivered. The catalog filters cover faculty, level, subject, campus, delivery mode, and day; filtering by prerequisite eligibility or by seat availability was not built. It is recorded as remaining work in the testing summary report and in the retrospective.

The bug cleanup pass also landed. The fixes covered the registration service and enrollment controller, the student repository, the course summary card and course registration page, the timetable after a drop or swap, and response handling in the front-end course service.

## Assessment
The feature freeze held. Nothing new was started, and the sprint was spent where we planned to spend it. The core registration workflow of search, filtering, course details, cart, register, drop, swap, timetable with conflict detection, and admin management is functional end to end against the seeded database, which is what we set as our MVP.

Documentation is the part that is behind. Drafts exist for the back-end and front-end sections, but they have not been assembled into a single deliverable, and the wireframes have not yet been updated to match the screens as built.

## Issues raised
- Repository hygiene: the frontend dependency, build, and Vite cache directories were committed on July 24 even though `.gitignore` already excludes them. Roughly 2,300 files need to be untracked so the submitted repository is clean.
- Course planning and degree progress (US-05, US-11, issue #14) is still open. The back-end supports it, but there is no front-end surface for it, so it stays out of the MVP.

## Remaining work and assignments
- Ahmed Nafees: untrack the committed dependency and build directories, and assemble the final submission folder.
- Nick Kunde-Lenny: finish the back-end API and schema documentation.
- Matthew Kondratowicz: finish the controller and routing documentation, and verify the setup and run instructions from a clean checkout.
- Alex Near, Ryan Chisholm, and Naram Yashooa: finish the front-end screen and component documentation.
- Ayush Gogne, Isabel Katai, and Manha Malik: update the wireframes to match the built screens and finish the design write-up.
- Everyone: submit a contributions summary for the final README by the retrospective.

## Status
On track for submission. The remaining work is documentation and cleanup, not code.
