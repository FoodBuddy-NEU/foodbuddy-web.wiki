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

### 🏁 Sprint Review with Product Owner (Sprint 3)

- Product Owner Demonstration
- Format: Live demo held during class, showcasing the progress and completed features from Sprint 3 through the deployed FoodBuddy application.

During the session, the team demonstrated all major Sprint 3 deliverables, including:
* Tag-based restaurant search (healthy, low-cost)
* Group search improvements (username, date, and group name)
* Early UI cleanup and dark/light mode refinements
* Email verification flow
* User profile updates and display enhancements
* Backend support for new filtering logic and LLM-driven tag processing

#### Product Owner Feedback

The Product Owner (PO) expressed satisfaction with the progress shown in Sprint 3 and confirmed that the team was moving in the right direction. He highlighted that the functionality delivered during this sprint demonstrated clear improvement over Sprint 2, especially in system reliability and UI flow completeness.

However, he also outlined several important areas for continued refinement before the final release:

##### 1. Continue Polishing UI Consistency (High Priority)
While improvements were visible, the PO emphasized that additional refinement is needed to make the interface feel cohesive:
* Resolve remaining dark/light mode inconsistencies
* Polish visual spacing, color contrast, and typography
* Ensure predictable UI behavior across components

He noted that the app is functional but still visually uneven in certain areas.

##### 2. Perform Usability Studies to Strengthen Overall UX
The PO encouraged the team to begin formal—or even lightweight—usability checks:
* Observe how new users navigate group creation and search
* Identify friction points or unclear flows
* Improve labeling, instructions, and visual hierarchy

He emphasized that FoodBuddy is reaching a feature-complete stage, making UX refinement the next major focus.

##### 3. Further Improve Group-Related Features

Group features are central to FoodBuddy’s value, and the PO asked for deeper improvements, including:
* More intuitive group-search interactions
* Smoother navigation between group and restaurant views
* Clearer access states (public vs. private groups)
* Better consistency in how group information is displayed

These enhancements will make group dining coordination more seamless and appealing.

### 🌀 Sprint 4 Retrospective

#### 📊 Velocity Analysis
* Sprint 3 Velocity: ~53 points
* Sprint 4 Planned: ~45–50 points (after recalibrating and accounting for early academic deadlines)
* Sprint 4 Actual: ~67 points completed (including several items finished early or carried in as UI polish)

#### Comparison & Lessons Learned
Sprint 4 exceeded its planned capacity because several polishing tasks were completed earlier than expected, and the team regained strong momentum in the second half of the sprint. Unlike earlier sprints, the story-point scale remained consistent, tasks were more granular, and velocity reflected actual productivity rather than inflated estimates.

The burndown chart shows a slow start due to academic constraints, followed by rapid progress and tight alignment with the ideal burn line by the final days — indicating improved predictability and sustainable throughput.

