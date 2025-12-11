### 📅 Daily Standups – Sprint 4 Summary

#### Standup #1 – Early Sprint (Days 1–4)

Issues / Story Points Discussed:
* #21 Bill-splitting tool (13 pts)
* #18 Pre-ordering function (13 pts)

Key Themes: Slow start due to academic deadlines
The team aligned on the two largest features early on but made limited progress during the first few days of the sprint. This corresponds directly with the flat line at the start of the burndown chart.

Blockers Discussed:
* All three team members were balancing exams, final-semester submissions, and other coursework.
* Bill-splitting flow required clarification on tax/tip logic, which pushed implementation to later in the week.
* Pre-ordering UI flow needed API refinements before development could begin.

#### Standup #2 – Mid-Sprint (Days 5–9)

Issues / Story Points Discussed:
* #47 Group search by username (3 pts)
* #48 Group search by date & group name (3 pts)
* #65 Dining time & restaurant filter (8 pts)

Key Themes: Work acceleration + resolving integration complexity
This is the period where the burndown chart begins showing significant drops, reflecting multiple tasks being completed in fast succession.

Blockers Discussed:
* Group-search queries returned incomplete results due to indexing mismatches between local/dev setups.
* Dining-time filtering required additional query optimization to ensure performance for larger restaurant lists.
* Several UI inconsistencies appeared when combining group search results with tag-based filtering, resolved through coordinated debugging.

#### Standup #3 – Final Week (Days 10–14)

Issues / Story Points Discussed:
* #69 Profile display from friend list (5 pts)
* #71 Public/Private group access (8 pts)
* #63 Theme adaptation & UI consistency (3 pts)
* #64 Profile edit improvements (5 pts)

Key Themes: Cleanup, polishing, and bringing the sprint across the finish line
This phase corresponds to the final steep downward slope in the burndown chart, reflecting rapid completion of smaller tasks.

Blockers Discussed:
* Public/private group toggles required backend permission checks that were not fully implemented in earlier iterations.
* Profile image fallback behavior caused layout shifts on mobile; resolved with additional responsive styling.
* Theme adaptation revealed several hidden dark-mode/light-mode inconsistencies that needed cleanup.
* Minor validation errors surfaced in the profile edit page during QA and were addressed before final testing.

<img width="1000" height="500" alt="output" src="https://github.com/user-attachments/assets/f39ae0e9-a19f-4d37-9a5a-4fe1de95c733" />
