Deliverable 3: Chronological Team Execution & Git Workflow Guide (`TEAM-WORKFLOW.md`)
Write a clear, beginner-friendly step-by-step guide for the team (**PM**, **James / Dev 1**, **Christian / Dev 2**, and **Emman / Dev 3**) explaining:
1. **How to Execute a Trello Card:** Moving cards (`Sprint 1 -> In Progress -> In Review -> Done`), branching from `develop` in Git Bash (`<dev>/<card-id>-<short-slug>`), running Copilot Agent Mode, verifying output, staging strictly owned files (`git add <exact-path>`, never `git add .`), and committing with `type(scope): summary (CARD-ID)`.
2. **Chronological Sprint 1 Day-by-Day Roadmap (Days 1–10):**
   - Clearly distinguish **Days 1–2** (direct foundation pushes to `develop` + hand-off signals like *"Backend repo ready"*, *"Web repo ready"*, *"Foundation pushed"*) vs. **Days 3–10** (feature branches + PRs into `develop`).
   - Show exact dependencies and hand-offs between James, Christian, and Emman so nobody is blocked.
3. **Pull Request, Review Ring & Merge Rules:**
   - Who reviews whom (James → Emman, Christian → James, Emman → Christian).
   - Who merges what (Developers never merge their own PRs or push to `main`; PM uses **Squash and merge** into `develop` daily, and merges `develop -> main` on Day 10 after the Sprint Review demo).
