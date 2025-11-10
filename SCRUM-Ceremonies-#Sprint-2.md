## **Daily Standups**

**Standup #1 – Oct 29**
* Issues / Story Points Referenced: #27 (Code Refactoring from Sprint 1 – 3 pts), #31 (Set Up Code Review Process on GitHub – 5 pts)
* Blockers Discussed: Needed automated build and lint checks → resolved by configuring GitHub Actions for CI.
* Burn Chart Trend: Sprint began at ≈ 63 story points; dropped to ≈ 55 after refactor and pipeline setup by Day 2.

**Standup #2 – Nov 2**
* Issues / Story Points Referenced: #24 (Display Restaurant Pictures – 5 pts), #28 (Implement User Account Creation & Login – 8 pts)
* Blockers Discussed: Google Auth redirect URL failed on Vercel; fixed by adding the authorized domain in Firebase console.
* Burn Chart Trend: Mid-sprint velocity increase (≈ 55 → 40 points); team realigned to the ideal trend line.

**Standup #3 – Nov 6**
* Issues / Story Points Referenced: #30 (Add Logo and Short Description – 5 pts), #34 (Implement Light/Dark Mode Switch – 3 pts)
* Blockers Discussed: Minor CSS conflicts during theme merge → resolved by centralizing theme context logic.
* Burn Chart Trend: Smooth decline to ≈ 30 remaining points; no new blockers introduced.


<img width="1000" height="500" alt="c92a26cac1662c72a1c43503f7e48f5c" src="https://github.com/user-attachments/assets/d8f20ae0-3407-4feb-b704-ae35dca7f01e" />

(Burndown chart shows steady progress from ≈ 63 → 0 points across 14 days; indicating consistent velocity and balanced workload.)

## **Sprint Review with Product Owner**
### **Product Owner Demonstration**
Format: Live demo held October 30 during class, presenting the deliverables completed in Sprint 1 (Oct 22 – Oct 26) through the deployed FoodBuddy web application.

**Completed Acceptance Criteria Demonstrated in Deployed Environment:**
* Restaurant Listings: Implemented a working restaurant list and detail view displaying mock restaurant data with names, cuisine types, ratings, and price indicators.
* Restaurant Search & Filter: Added search, sorting, and filter features to help users locate restaurants efficiently.
* Deal Information: Created a dedicated page for restaurant deals with description and pricing details.
* Frontend Migration: Rebuilt the app from React Native / Expo Go to a web application using Next.js and React for broader usability and public testing.
* Deployment: Successfully hosted on Vercel, allowing the Product Owner to access and test the application without installations.
* UI Foundations: Established responsive layouts, consistent styling, and reusable components for restaurant cards and detail pages.
* Documentation: Added a comprehensive README file covering local setup, development workflow, and testing instructions.

### **Product Owner Feedback Captured (Based on Sprint 1 Results)**
**Met / Exceeded Expectations:**
* The team showed strong technical adaptability by rebuilding the entire project on a new tech stack within one sprint.
* The live Vercel deployment simplified testing and review; UI was clean, functional, and user-friendly.

**Needs Revision / Enhancements Requested:**
* Add Brand Identity: Include the FoodBuddy logo and short homepage description to strengthen brand recognition.
* Add Source Attribution: Credit Yelp for restaurant data and images to enhance transparency.
* Enable Functional Feedback and Contact Forms: Allow both users and restaurant owners to submit feedback and inquiries.
* Integrate Distance Display: Show distance from user to restaurant on each card for better context.
* Improve Visual Accessibility: Refine color palette and spacing to increase readability.

**New Requirements / Priority Changes (for Sprint 2):**
* Implement homepage branding and source credit (#29, #30).
* Build functional contact and feedback forms (#32, #33).
* Integrate distance calculation and display (#26).
* Add dark/light mode toggle for accessibility (#34).
* Finalize CI/CD pipeline and establish code-review process (#27, #31).

**Follow-Up (Planned for Sprint 2)**
All feedback from this review was converted into Sprint 2 stories and successfully implemented to enhance FoodBuddy’s brand identity, usability, and technical stability.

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