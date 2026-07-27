# Project Retrospective
_July 27, 2026_

A closing retrospective on the Course Registration Dashboard: what we shipped, what we learned, and what remains on the board as future work.

## What we shipped
The MVP covers the full registration workflow:
- Email authentication with sessions and protected routes.
- Course catalog search with multi-filter, including eligibility and availability filtering.
- Course and section details, with a summary card on the registration screen.
- Cart, register, drop, and swap, with prerequisite and co-requisite validation and waitlists.
- A weekly timetable with time-conflict detection.
- Admin management of courses, sections, and terms.

All of it runs against a seeded MySQL database through a REST API, with the React client wired to the real endpoints rather than mock data.

## What went well
- The back-end got ahead of schedule in Milestone 2, delivering a working API instead of the stubbed endpoints the milestone required, which let the front-end integrate against real data much earlier than planned.
- Splitting the front-end by screen let several people work in parallel without stepping on each other.
- The pull-request workflow caught integration problems before they reached `main`.
- Holding the feature freeze in the final sprint is a large part of why the core workflow was finished and stable in time.

## What we would do differently
- We hit repeated merge conflicts and a few revert and reapply cycles on the front-end, mostly from long-lived branches. Smaller, shorter-lived branches would have avoided most of that.
- Dependency and build directories were committed by accident despite being listed in `.gitignore`, which cost cleanup effort late in the project.
- The wireframes drifted from the implementation as the data model settled around CRN-based registration and conflict detection. Updating the designs as we changed them, rather than at the end, would have been cheaper.
- Documentation was left to the final sprint. Writing it alongside each feature would have spread the load.

## Future plans
These items remain open on the Kanban board. They were scoped out of the MVP deliberately, and are what we would pick up next:
- Course planning and degree progress (US-05, US-11, issue #14), a Should have. The back-end supports plans, credits, and degree progress, but there is no front-end surface for it. It needs a plan summary showing total credits and hours, and a degree progress view listing core and major requirements.
- Eligibility and availability filtering (US-17, US-19, issue #16). The catalog filters cover faculty, level, subject, campus, delivery mode, and day. Filtering to only the sections a student is eligible for, or only those with seats left, was not built, and the issue was closed as out of scope rather than delivered.
- Mobile responsive audit (US-12, issue #11), a Should have. We built and tested for desktop. It needs no horizontal scroll at 375px, a timetable that collapses to a daily list under 768px, and touch targets of at least 44px.
- Export and print calendar (US-21, issue #3), a Could have. A print or export action for the weekly schedule, with a clean paper layout that excludes site navigation.
- Customizable registration view columns (US-24, issue #2), a Could have, and the one item here that is partly built. The registration table has a working Columns control that toggles fields such as Instructor, Room, and Credits, and changes apply immediately, which is the behaviour covered by test case TC-14 in the testing report. What is missing is persistence: the selection resets on reload because it is held in component state rather than saved for the user. The issue stays open until preferences survive a session.
- Rate My Professor integration (US-23, issue #1), a Could have and the hardest of them, since it depends on an external source. It would show instructor ratings on course details, fall back to a no rating available state, and never block page load.

Most of these were flagged as deferrable back in Milestone 2 planning, so little here came as a surprise at the end. The exception is eligibility and availability filtering, which was carried as in scope for most of the term and only dropped late.

## Testing
Testing is covered in full by the Milestone 3 testing summary report. In brief: two automated unit tests cover the pure utility functions behind the registration table, `buildRows` and `formatSchedule`, and both pass. They use the Node.js built-in test runner and need no database or running server, so they can be run from a clean checkout with `node --test tests/courseRegistrationUtils.test.js` inside `frontend`. Everything else was verified manually against the live back-end and a seeded MySQL database, across seventeen test cases spanning login and role enforcement, search and filtering, the summary card, cart and registration, the timetable, drop, admin course creation, and the offline fallback banner. Three bugs were found and fixed during this pass: role separation on the sign-in buttons, the Add to Plan button closing the summary card without adding the section, and a routing error that stopped registration requests from reaching the back-end.

## Contributions over the term
Summarized from the commit and pull-request history on `main`. Design, documentation, and review work is under-represented by commit counts, so the notes below say what each person owned rather than how many commits they landed.

- Nick Kunde-Lenny (Scrum Master, back-end): the REST API, database schema, authentication and sessions, and the registration and conflict logic, delivered in pull request #20. Also the README run instructions and team roles (#33), the Milestone 2 database create statements (#34), sprint planning, and the wiki records.
- Ahmed Nafees (repository and integration, front-end): the largest share of the commit history. Repository restructuring into the backend and frontend monorepo (#22), branch synchronization and post-merge fixes (#23, #29, #31, #32), course search and registration (#26), the admin conflict resolution merge (#35), the timetable, dashboard, and sidebar screens, wiring the front-end to the back-end APIs, and the final bug cleanup pass.
- Matthew Kondratowicz (back-end): controllers and routing.
- Alex Near (front-end): the login and course registration views (#21).
- Ryan Chisholm (front-end): the dashboard and timetable pages (#27) and the conversion of static CSS pages into React components (#28).
- Naram Yashooa (front-end): the course summary card modal shown on course row click (#24).
- Ayush Gogne, Isabel Katai, and Manha Malik (UI and UX): wireframes for the core screens, the design direction the front-end was built against, and the project proposal and documentation drafting from Milestone 1 onward.

Evidence for all of the above is in the repository history: 35 pull requests, reviewed and merged into `main`, plus the issue board where each user story was tracked from open to closed.

## Closing
The project met its original goal of replacing the manual, multi-page course selection process with a single integrated workflow including conflict detection and admin tooling. The backlog above is the natural next iteration.
