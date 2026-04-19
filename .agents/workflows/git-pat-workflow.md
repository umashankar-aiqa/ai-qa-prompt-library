---
description: Automated Git workflow using HTTPS with Personal Access Token (PAT)
---

This workflow automates the process of committing and pushing changes to GitHub using a Personal Access Token (PAT) for authentication, bypassing the need for the `gh` CLI.

1. **Analyze changes**: Examine all current modifications in the workspace and staged area using `git status` and `git diff`.
2. **Consolidate commit message**: Generate a single, detailed commit message that captures all architectural and content changes.
3. **Sync with main**: Pull the latest updates from the remote `master`/`main` branch to ensure no conflicts.
4. **Branching**: Create a unique feature branch (e.g., `feature/description`) for the current changes.
5. **Commit**: Apply the changes to the new branch with the local identity (e.g., `umashankar-aiqa`).
6. **Push with PAT**: Push the branch to the remote repository using the PAT-authenticated URL:
   `https://<USERNAME>:<PAT>@github.com/<OWNER>/<REPO>.git`
7. **Pull Request**: Open the GitHub repository in the browser and create a Pull Request from the feature branch to `master`.
8. **Safety Guard**: **NEVER push directly to the main/master branch** to maintain repository integrity.
