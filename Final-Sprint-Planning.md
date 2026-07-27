# Final Sprint Planning
_July 19, 2026_

Planning notes for the final sprint. With the core registration workflow already working end to end, this sprint is about stabilizing what we have and producing the final documentation rather than starting new features.

## Priorities
1. Bug cleanup first. No new Must have or Should have features are being picked up this sprint.
2. Closing out the board items that are largely built but were never verified against their acceptance criteria.
3. Final documentation, split across the team so it does not fall to the last day.

## Bug and cleanup work
Open board items to finish and verify:
- Auth flow and protected route prompts (US-01, issue #4), including redirect behaviour on every protected route.
- Timetable conflict detection (US-06, US-16, US-18, issue #9), with conflict highlighting checked against the registered course set.
- Admin course and term management (US-13, US-14, issue #7), finishing the admin screens against the real endpoints.
- Eligibility and availability filtering (US-17, US-19, issue #16), covering prerequisite and seat availability filters in the catalog.

Defects raised in the meeting, to be fixed alongside the above:
- Registration and enrollment edge cases: drop and swap leaving stale enrollment state, plus validation gaps in the registration service.
- Course summary card and course registration page: modal and cart interactions that do not reflect the current enrollment state.
- Timetable page: rendering of registered sections after a drop or swap.
- Front-end course service: inconsistent handling of back-end API responses.

## Documentation assignments
- Nick Kunde-Lenny: back-end documentation, covering the API reference, database schema, and registration and conflict logic.
- Matthew Kondratowicz: controller and routing documentation, plus the setup and run instructions.
- Ahmed Nafees: integration and repository documentation, and assembling the final submission folder.
- Alex Near and Ryan Chisholm: front-end screen documentation for login, dashboard, course registration, and timetable.
- Naram Yashooa: component level documentation for shared front-end components.
- Ayush Gogne, Isabel Katai, and Manha Malik: updated wireframes and the UI and UX write-up, reflecting the screens as built rather than as originally designed.
- Everyone: a short contributions summary for the final README, in the same format used for Milestone 2.

## Decisions
- Feature freeze for the rest of the project. Could have items stay in the backlog and are documented as future work.
- Sprint review set for July 26 to assess progress and assign whatever remains.
- Final retrospective on July 27, before submission.
