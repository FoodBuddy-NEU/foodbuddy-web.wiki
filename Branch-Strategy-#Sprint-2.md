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

## **Branch protection rules configured**

**main branch protection**
* ✅ Requires at least 1 PR review approval before merging.
* ✅ Requires passing CI checks (GitHub Actions build + lint).
* ✅ Direct commits blocked — no force-pushes; only merges through approved PRs.
* ✅ Status checks enforced — all commits must pass before merging.

**dev-test branch protection**
* ✅ Requires at least 1 PR review approval before merging.
* ✅ Requires passing CI checks (build + lint).
* ✅ Direct commits blocked to keep the testing environment stable.
* ✅ Used for integration testing before promoting to main.

Evidence: GitHub Settings → Branches screenshot shows required status checks and “restrict who can push” enabled for both main and dev-test, ensuring consistent code-review enforcement and CI validation across the entire workflow.

<img width="1000" height="180" alt="image" src="https://github.com/user-attachments/assets/f59e7910-3d38-4fe5-aadc-59ffcd82baa1" />
<img width="1000" height="1500" alt="image" src="https://github.com/user-attachments/assets/d1177fde-abc4-413c-8ba9-3ec44dd36edd" />

