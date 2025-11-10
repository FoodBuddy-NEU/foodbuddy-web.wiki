## **Branch structure implemented**

**main** — production-ready only.
* Source of truth for final deployments (Vercel is linked to main).
* Updated only via PRs from dev-test after all checks pass.

**dev-test** — integration branch for stable, tested code.
* All features are merged here first for end-to-end testing and QA.
* Acts as the “release candidate” branch before promoting to main.

**Feature branches** — one per feature/issue, named consistently: feat/<short-description>
Examples: feat/user-auth
(Occasional fixes use fix/<short-description> if applicable.)

**Flow:**
feat/* → PR → dev-test → QA, CI pass → PR → main (deployment)