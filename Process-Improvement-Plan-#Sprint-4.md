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

<h2 data-start="1926" data-end="1965">Specific Improvements Implemented</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Improvement | Owner
-- | --
Splitting large feature requests into smaller tasks | Mason
Adding edge cases + mobile behavior to AC | Yu Chen
Quick refinement check-in during standups | Entire Team

</div></div>

## Sprint 3 Capacity Planning:

### 1. Velocity Basis
Because Sprint 2 story points were inflated, we recalibrated our estimation scale in Sprint 3.
Thus, although Sprint 3 velocity appears lower numerically, the team’s actual productivity has not decreased—the points are simply estimated in smaller chunks.

### 2. Team Availability
All team members are available for the full sprint, but with the following considerations:
One member assisting with API integration

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-fddb58bd-7fff-3e25-f84d-1634b2cd38f8"><p dir="ltr" style="line-height:1.38;margin-top:12pt;margin-bottom:12pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Based on realistic velocity and new point scale, Sprint 3 commits to:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Task | Effort Points | Assignee
-- | -- | --
Implement restaurant search by “healthy” and “low-cost” tags (#16) | 3 | Yu Chen
Tag deals with “Solo-Meal” (#15) | 3 | Yu Chen
Group creation & invitation (#14) | 13 | Mason & Yangcheng
Implement API for tags using LLM (#13) | 13 | Yu Chen
Fix light mode tag display issue (#46) | 8 | Yu Chen
Implement user profile (#50) | 5 | Yu Chen
Implement Email verification (#55) | 8 | Yu Chen

</div></b>

### 4. Buffer for New Practices

Allocate buffer for:
* Running local E2E tests prior to merging
* Code review improvements
* Ticket refinement meetings

This ensures new processes do not negatively impact delivery.