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
- Mobile responsive audit (US-12, issue #11), a Should have. We built and tested for desktop. It needs no horizontal scroll at 375px, a timetable that collapses to a daily list under 768px, and touch targets of at least 44px.
- Export and print calendar (US-21, issue #3), a Could have. A print or export action for the weekly schedule, with a clean paper layout that excludes site navigation.
- Customizable registration view columns (US-24, issue #2), a Could have. A control to toggle columns such as Instructor, Room, and Credits, applying immediately and persisting across sessions.
- Rate My Professor integration (US-23, issue #1), a Could have and the hardest of them, since it depends on an external source. It would show instructor ratings on course details, fall back to a no rating available state, and never block page load.

All five were flagged as deferrable back in Milestone 2 planning, so nothing here came as a surprise at the end.

## Closing
The project met its original goal of replacing the manual, multi-page course selection process with a single integrated workflow including conflict detection and admin tooling. The backlog above is the natural next iteration.
