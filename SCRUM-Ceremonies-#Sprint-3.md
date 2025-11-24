## **Daily Standups**

**Standup #1 – Oct 29**
* Issues / Story Points Referenced: #27 (Code Refactoring from Sprint 1 – 3 pts), #31 (Set Up Code Review Process on GitHub – 5 pts)
* Blockers Discussed: Needed automated build and lint checks → resolved by configuring GitHub Actions for CI.

**Standup #2 – Nov 2**
* Issues / Story Points Referenced: #24 (Display Restaurant Pictures – 5 pts), #28 (Implement User Account Creation & Login – 8 pts)
* Blockers Discussed: Google Auth redirect URL failed on Vercel; fixed by adding the authorized domain in Firebase console.

**Standup #3 – Nov 6**
* Issues / Story Points Referenced: #30 (Add Logo and Short Description – 5 pts), #34 (Implement Light/Dark Mode Switch – 3 pts)
* Blockers Discussed: Minor CSS conflicts during theme merge → resolved by centralizing theme context logic.


## **Sprint Review with Product Owner**
### **Product Owner Demonstration**
Format: Live demo held during class, presenting the deliverables completed in Sprint 2 through the deployed FoodBuddy web application.

### Product Owner Demonstration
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

## **Sprint Retrospective**
### **Velocity Analysis**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b3cf28c8-7fff-8343-3733-1f2bd9a53aef"><div dir="ltr" style="margin-left:0pt;" align="left">
Sprint | Planned Points | Actual Completed | Notes
-- | -- | -- | --
Sprint 1 | 32 | 32 | Lack of CI/CD process slowed initial progress but did not impact delivery.
Sprint 2 | 63 | 63 | All features completed on schedule with no carry-overs.

</div></b>

**Comparison and Lessons Learned:**
Breaking large features into smaller, trackable stories improved estimation accuracy and team focus. A stable CI pipeline in Sprint 2 enabled continuous delivery and consistent velocity.

### **Process Retrospective**
* What Went Well (celebrate wins!): ✅ Clear communication, smooth frontend-backend collaboration, and on-time delivery of all planned scope.
* What Could Be Better:  Automated github actions could’ve been implemented earlier, we weren’t checking build errors before push which delayed QA a lot
* Specific Improvements for Sprint 3: Implement ESLint + npm build pre-commit hooks and set up automatic preview deployments for each PR to speed up QA.

### **New Practices Evaluation**
* Testing: Unit tests for Auth and Distance features (~70 % coverage)
* CI/CD Pain Points: Early Vercel build failures due to missing Firebase keys → resolved by centralizing .env configuration.
* Code Review Effectiveness: GitHub workflow (#31) ensured every merge was reviewed and linted, enhancing code consistency and maintainability.


### **Action Items with Owners (Completed in Sprint 2)**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c43b4713-7fff-b3dd-79ea-e39b0fafd858"><div dir="ltr" style="margin-left:0pt;" align="left">
Improvement Implemented | Owner | Result
-- | -- | --
Added FoodBuddy logo, homepage description, and Favicon to establish brand identity (#30) | Yu & Yachen | Implemented and deployed on homepage
Added Yelp data and image source credit at bottom of restaurant detail pages (#29) | Yu | Completed and verified in deployed version
Built functional contact form and menu feedback forms for both users and restaurant owners (#32 & #33) | Yu & Yangcheng | Fully working; submissions stored in Firebase
Integrated distance display on restaurant cards (#26) | Yu | Implemented and formatted for consistency
Allow users to bookmark restaurants (#15) | Yangcheng | Implement working bookmark page and button
Added dark/light mode toggle with improved button contrast and accessibility (#34) | Yu | Completed; persistent state across sessions
Established CI/CD pipeline and GitHub branch protection for stable automated deployment (#27 & #31) | Yachen & Yu | CI checks and protected branches now active

</div><br /></b>