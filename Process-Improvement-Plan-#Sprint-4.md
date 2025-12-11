## Sprint 3 Retrospective Analysis documented:

### Sprint Velocity
* Planned story points: ~53
* Completed story points: ~53

Because Sprint 3 used a recalibrated story-point scale (smaller, more precise point values), the numerical velocity appears lower than Sprint 2. However, the team’s actual productivity remained consistent. The more granular estimation method resulted in more accurate sizing and improved planning.

### Tickets Completed vs. Planned

All committed Sprint 3 items were delivered, including both feature development and quality-of-life improvements:

#### Feature Implementations
* Restaurant search by “healthy” and “low-cost” tags (#16)
* Tagging restaurant deals with “Solo-Meal” (#15)
* Group creation & invitation flow (#14)
* LLM-powered tag generation API (#13)
* User profile page (#50)
* Email verification flow (#55)
* Bug Fixes + UI Polish
* Light-mode tag display issue resolved (#46)

#### Process Improvements
* Local E2E test runs integrated into workflow
* Expanded code review practices
* Ticket refinement ceremonies added to maintain clarity and alignment

No major items slipped into the next sprint. Sprint 3 fully met its commitments.

### ✅ What Went Well

1. All Sprint Commitments Fully Delivered
Every item planned for Sprint 3—including major features like group creation, LLM-powered tag generation, email verification, and the user profile—was completed on time. This shows strong alignment with our recalibrated estimation and improved task focus.

2. Effective Collaboration Across Roles
The team coordinated well during feature-heavy work. Pairing on high-complexity tasks (e.g., group creation & invitation flow) improved throughput and shared understanding of the system’s architecture.

3. Better Clarity Through Recalibrated Estimation
Using a smaller, more realistic story-point scale allowed the team to plan a sprint that matched both capacity and complexity. This resulted in predictable, sustainable pacing.

### What Didn’t Work / Pain Points

1. Some Tickets Were Still Too Large
Even with the recalibrated scale, a few tickets—particularly those involving new flows or backend + frontend integration—were broader than expected. This made estimation harder and increased the cognitive load during development.

2. Acceptance Criteria Lacked Precision
Several tickets did not fully specify edge cases, error states, or UI variations. Developers often had to clarify details mid-sprint, which led to small delays and fragmented focus.

3. No Shared Template for Refinement or Ticket Structure
Tickets varied in detail and formatting. Without a unified approach, some requirements were interpreted differently, making it harder to estimate consistently across team members.

## Ticket Quality Improvements:

### 1. Improved Granularity
In Sprint 3, several issues turned out to be broader than expected. For Sprint 4, we aligned on clearer boundaries:

* A ticket should represent one user action or flow, not an entire feature.
* Anything above 8 points gets automatically broken down or re-estimated.
* UI work and backend logic should be separated unless they are tightly coupled.

Impact on Sprint 4:
* This allowed us to break larger features (e.g., bill-splitting, pre-ordering, group filters) into clearer, more testable chunks, which improved sizing accuracy.

### 2. Enhanced Acceptance Criteria

We simplified our format to make tickets easier to implement and test:

Each ticket now must include:
* Main success criteria
* 1–2 edge cases
* Expected behavior on mobile + light/dark mode (if UI-related)

Impact on Sprint 4:
Tickets like filter color fix, mobile navbar fix, and group access toggle now have clearer, testable expectations.

### 3. Better Estimation Practices
To address inconsistent sizing from earlier sprints, we introduced small tweaks:
* Use a reference task for 3, 5, and 8 points.
* Quickly check for hidden complexity (API, validation, mobile UI).
* Re-estimate if AC changes during refinement.

Impact on Sprint 4:
Group search tickets (#47, #48) and profile-related tasks (#63, #64, #69) were sized more consistently as smaller pieces of work.

### 4. Specific Improvements Implemented

Improvement | Owner
-- | --
Splitting large feature requests into smaller tasks | Mason
Adding edge cases + mobile behavior to AC | Yu Chen
Quick refinement check-in during standups | Entire Team


## Sprint 4 Capacity Planning:

### 1. Velocity Basis

Sprint 3 completed velocity: 53 points
Adjusted Sprint 4 capacity: 45–50 points
(Accounts for testing, review, and our new ticket-quality practices)

After removing #17 and #22, the active Sprint 4 workload lands within this target range once completed items are excluded from the point calculation. This results in a balanced sprint with enough room for quality improvements and feature stabilization.

### 2. Team Availability
All members are fully available for Sprint 4.

Roles & Focus Areas:
* Yu Chen: UI polishing, profile features, theme consistency, API refinements
* Yangcheng: Group search, filtering logic, restaurant selection
* Mason: Ticket refinement, E2E testing, code reviews, user-flow consistency

No major availability risks identified.

#### Sprint 4 Workload Chart

<html><head></head><body>
# | Ticket Title | Effort Points | Status
-- | -- | -- | --
21 | Bill-splitting tool with tax/tip calculation | 13 | In Progress
18 | Enable pre-ordering function | 13 | In Progress
47 | Implement group search by username and restaurant name | 3 | In Progress
48 | Implement group search by filtering by date and group name | 3 | In Progress
65 | Add dining time & restaurant selection in group page + time-based restaurant filter | 8 | In Progress
69 | Implement profile display from friend list | 5 | In Progress
71 | Enable public & private group access and display | 8 | In Progress
58 | Fix filter color issue under dark mode | 3 | Done
59 | Fix navigation bar display bug on mobile | 3 | Done
63 | Improve theme adaptation & UI consistency | 3 | Done
64 | Improve profile edit page + preset avatars + detailed errors | 5 | Done

</body></html>

### 4. Buffer for New Practices

We intentionally reserved time for:

🔹 Local E2E Testing

Focus on high-complexity flows: bill-splitting, pre-ordering, group filters.

🔹 Strengthened Code Reviews

Checklist now covers:
* AC completeness
* Mobile responsiveness
* Light/dark mode behavior
* Error/validation states