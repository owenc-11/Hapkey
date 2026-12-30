# Repository Agent Instructions

## Git & Pull Request Rules

When working on this repository, you must strictly follow a safe branch-and-review workflow. Never push directly to `main` or merge your own changes.

1. **Create a Feature Branch:** Before making any edits, pull the latest changes from `main` and create a new, descriptive branch (e.g., `agent/add-login-validation` or `fix/header-alignment`).
2. **Stage and Commit Locally:** Group your edits into logical checkpoints and commit them locally using clear, concise commit messages describing *what* changed and *why*.
3. **Push the Branch:** Push your feature branch to the remote repository (`git push -u origin <branch-name>`). Do not push to `main`.
4. **Open a Pull Request (PR):** Once your changes are pushed and verified, open a Pull Request targeting `main` (using the GitHub CLI `gh pr create` or your GitHub integration).
5. **Summarize for Review:** In the Pull Request description, provide:
   - A high-level summary of the changes made.
   - A list of modified or created files.
   - Any testing steps or edge cases to verify before merging.
6. **Stop and Wait:** Do not merge the Pull Request yourself. Leave it open for review and final approval.
