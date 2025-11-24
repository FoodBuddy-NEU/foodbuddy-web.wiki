## **Daily Standups**

### Standup #1 – Week 1
Issues / Story Points Referenced:

* #16 (Restaurant Search by Tags – 3 pts), #15 (Solo-Meal Tag – 3 pts)

Blockers Discussed:

* CI pipeline running full E2E tests on every push caused long delays. Began adjusting workflow and caching strategy.

### Standup #2 – Mid-Sprint

Issues / Story Points Referenced:
* #13 (LLM Tag API – 13 pts), #14 (Group Creation & Invitation – 13 pts)

Blockers Discussed:

* LLM API integration produced inconsistent outputs between local and deployed environments; resolved with schema tweaks and additional test cycles.

### Standup #3 – Final Week

Issues / Story Points Referenced:

* #46 (Fix Light-Mode Tag Display – 8 pts), #50 (User Profile – 5 pts), #55 (Email Verification – 8 pts)

Blockers Discussed:

* Firebase email verification setup required additional configuration; minor UI bugs surfaced during light-mode QA and were addressed before deployment.


## **Sprint Review with Product Owner**
### **Product Owner Demonstration**
Format: Live demo held during class, presenting the deliverables completed in Sprint 2 through the deployed FoodBuddy web application.

During class, the team conducted a live demo of all completed Sprint 2 features. The demonstration focused on:
* Meeting acceptance criteria for each completed ticket
* Showing new features working in the deployed environment
* Highlighting improvements in branding, UI/UX, bookmarking, forms, and CI/CD stability

### Product Owner Feedback
The Product Owner expressed that the team’s overall progress was strong and aligned with expectations. The core functionalities delivered in Sprint 2 were approved. However, several areas for improvement were identified:
### Increase ticket granularity
* Current tickets are too broad and combine multiple tasks
* Future tickets should be broken down into smaller, measurable items for better scope clarity and tracking
* Reduce inflated effort point totals
* Too many tickets were assigned high point values
* The PO recommended recalibrating point estimates and trimming total effort for better sprint sizing

Optimize CI pipeline testing time
* The current CI pipeline runs slowly and blocks PR merges
* The PO emphasized improving test efficiency to avoid development bottlenecks

## Sprint Retrospective

### Velocity Analysis
* Sprint 1 Velocity: ~42 points
* Sprint 2 Planned: ~63 points
* Sprint 2 Actual: ~63 points

### Comparison & Lessons Learned:
Sprint 2 appeared highly productive on paper, but the velocity was inflated due to over-estimation (many tickets were assigned 8–13 points despite moderate complexity). After recalibration, the team agreed that smaller and more consistent point values would create a more realistic velocity baseline for Sprint 3.

### Process Retrospective

What Went Well
* All major Sprint 2 items were fully delivered, with no spillover into Sprint 3.
* Significant UI/UX improvements shipped successfully (branding, dark/light mode, distance display).
* User-facing features such as bookmark persistence and contact forms worked reliably in production.
* CI/CD pipeline with branch protection improved code stability and ensured safer merges.

What Could Be Better
* E2E tests triggered on every branch push caused major slowdowns.
* Ticket point estimates were too large and inconsistent.
* Some tickets combined multiple tasks (UI + backend + deployment), reducing clarity and ownership.

Improvements for Sprint 3
* Use smaller point ranges (1–8) and break all features into well-scoped subtasks.
* Add clear acceptance criteria and definition of done for every story.
* Run E2E tests only on main and rely on local parallel test runs for speed.
* Increase frequency of ticket refinement and code review touchpoints.

### New Practices Evaluation

Testing
* Local E2E testing improved reliability once developers began running tests before opening PRs.
* However, GitHub E2E execution remained slow until caching was introduced.

CI/CD Pain Points
* CI was the team’s biggest bottleneck early in the sprint.
* Long queues occurred due to full test suite execution and lack of caching.
* Improvements (dependency caching + separating PR lint/unit tests from E2E) made late-sprint development noticeably faster.

Code Review Effectiveness
* Branch protection ensured high-quality merges.
* Review comments were meaningful, and PRs became more focused after tickets were broken down.
* Adding pre-merge checks reduced the risk of regressions.

<h3 data-start="2538" data-end="2572"><strong data-start="2542" data-end="2572">Action Items (with Owners)</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Action Item | Owner
-- | --
Reduce point inflation and adopt consistent point scale | Entire Team
Break large tickets into smaller, measurable subtasks | Mason + Yu Chen
Improve acceptance criteria for all Sprint 3 stories | Mason
Optimize CI by reducing E2E runs and improving caching | Yangcheng
Run E2E tests locally before pushing to remote branches | Entire Team
Increase code-review discipline and PR size limits | Entire Team

</div></div>
<hr data-start="3053" data-end="3056">
<p data-start="3058" data-end="3183" data-is-last-node="" data-is-only-node=""></p>