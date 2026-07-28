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
- Eligibility and availability filtering (US-17, US-19, issue #16), covering prerequisite and seat availability filters in the catalog.

Admin course and term management (US-13, US-14) also needs finishing against the real endpoints. Its issue, #7, was closed back on June 29 during Milestone 2, so the remaining work is tracked through pull requests rather than through the board.

Defects raised in the meeting, to be fixed alongside the above:
- Registration and enrollment edge cases: drop and swap leaving stale enrollment state, plus validation gaps in the registration service.
- Course summary card and course registration page: modal and cart interactions that do not reflect the current enrollment state.
- Timetable page: rendering of registered sections after a drop or swap.
- Front-end course service: inconsistent handling of back-end API responses.

## Documentation assignments
We worked from the Milestone 3 deliverable list and assigned an owner to each item so nothing is left unclaimed:
- Testing summary report (2 to 5 pages, PDF), covering the test plan, per-case results, and honest known limitations. Nick Kunde-Lenny owns the back-end test cases and the report itself; Alex Near and Ryan Chisholm supply front-end test cases for the screens they built. If we submit automated tests, the report has to explain how to run them.
- Deployment and execution instructions in the README, verified from a clean machine rather than from a working checkout. Matthew Kondratowicz owns this, along with the controller and routing documentation.
- Final Kanban snapshot showing completed work and anything still outstanding. Nick Kunde-Lenny to capture it once the board settles.
- Final wiki reflection covering term progress, major decisions, and contribution evidence. Nick Kunde-Lenny to write it up from the existing entries and the pull-request history.
- Demo video, capped at 10 minutes: project goal and target users, architecture overview, an end-to-end feature walkthrough, one testing highlight, then limitations and next steps. Ahmed Nafees to record and narrate, with Naram Yashooa scripting the walkthrough order.
- Presentation slides, or a one-page visual overview of architecture, features, and responsibilities. Ayush Gogne, Isabel Katai, and Manha Malik, reusing the updated wireframes.
- Updated wireframes reflecting the screens as built rather than as originally designed. Ayush Gogne, Isabel Katai, and Manha Malik.
- Back-end API and schema documentation. Nick Kunde-Lenny.
- Repository and integration documentation, plus assembling the final submission folder. Ahmed Nafees.
- Everyone: a short contributions summary, in the same format used for Milestone 2, to feed both the README and the wiki reflection.

## Decisions
- Feature freeze for the rest of the project. Could have items stay in the backlog and are documented as future work.
- Sprint review set for July 26 to assess progress and assign whatever remains.
- Final retrospective on July 27, before submission.
