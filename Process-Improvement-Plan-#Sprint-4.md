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

### What Worked Well
1. UI/UX improvements were successfully delivered
* Branding elements (logo, favicon) deployed.
* Dark/light mode toggle improved accessibility and visual contrast.
* Distance display and layout consistency significantly improved presentation quality.

2. User interaction features performed reliably
* Bookmarking worked well across sessions.
* Contact forms for both users and restaurant owners functioned correctly and stored results in Firebase.
* Yelp data attribution was implemented professionally.

3. CI/CD pipeline and branch protection improved code stability
* Automatic deployments and protected branches ensured safer merges.
* GitHub Actions correctly performed build checks before deployment.

### What Didn’t Work / Pain Points

1. E2E tests caused severe delays during development
* In Sprint 2, every push to any branch triggered the full E2E test suite.
* GitHub Actions had limited parallel workers → long queues.
* Dependencies had to be installed on every run, increasing workflow duration.
* This slowed down PR reviews and overall development speed.

2. Story point estimates were too large
* Many issues were assigned 8–13 points even when actual complexity was moderate.
* This inflated the Sprint 2 velocity and made capacity planning unreliable.

3. Ticket granularity was insufficient
* Several issues combined frontend UI, backend integration, and deployment steps.
* Breaking them down would have improved clarity and load distribution.

## Ticket Quality Improvements:

### 1. Improved Granularity
Limit large issues and break them into sub-tasks.

Target scale:
* 1–3 points: small UI updates, styling fixes, static text changes
* 5–8 points: feature additions with moderate complexity
* 13+ points: reserved only for multi-layer features and split whenever possible

Ensure each ticket has:
* Clear acceptance criteria
* Clear definition of done
* Assigned owner(s)


### 2. Enhanced Acceptance Criteria

All Sprint 3 tickets include:
* Specific functional outputs
* UI/UX expectations
* Error-handling behaviors
* Deployment expectation (if applicable)

### 3. Better Estimation Practices
* Use Sprint 2 data to calibrate point sizes (we previously overestimated).
* Smaller point granularity results in more accurate velocity tracking.

### 4. CI/CD-Related Process Improvements
* E2E testing now only runs on main branch
* This prevents unnecessary test runs on feature branches.

Developers first run E2E tests locally with more parallel workers than GitHub’s limit. → Faster debugging and fewer wasted CI cycles.

CI workflow improved:
* Cache dependencies
* Separate unit tests from E2E tests
* Run quick lint/tests on PR branches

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