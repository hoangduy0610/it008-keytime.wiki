1. Primary Branch: `main`
2. Staging Branch: `develop`
3. Naming convention:

- For releases: `release/<release code or note>` **(Team lead will create this branch)**
- For features: `features/<Ticket code in JIRA Atlassian>`
- For bug fix: `bugfix/<Ticket code in JIRA Atlassian>`
- Hotfix production:  `hotfix/<Ticket code or note>`

4. Note:
- Always checkout from release branch (Except hotfix)
- After finish development, create PR back to release branch (enable squash commit option)
- With hotfix branch, create 2 PR to main and develop
- Reviewer after merge hotfix/features, make sure release branch is always ahead main and develop