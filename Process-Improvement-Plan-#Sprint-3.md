## Sprint 2 Retrospective Analysis documented:

### Sprint Velocity
* Planned story points: ~63
* Completed story points: ~63

The team over-estimated effort values in Sprint 2, assigning relatively large point values (8–13 points) to tasks that turned out to be smaller in complexity. As a result, Sprint 2 velocity appears higher than it actually was.

### Tickets Completed vs. Planned

All major items planned for Sprint 2 were completed:
* Branding (logo, favicon, homepage description)
* Yelp attribution and image credit updates
* Distance display on restaurant cards
* Contact forms and menu feedback forms
* Bookmark feature
* Dark/light mode toggle
* CI/CD pipeline setup + branch protection

No major spillover items were carried into Sprint 3.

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
