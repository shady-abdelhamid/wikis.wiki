The application is developed using modified Feature model. Developers cannot commit to **main** branch (protected).  All features are developed in feature branches. A feature can then be merged into main using Pull request (PR).

## Branching

our [project] trunk branch is **main**. [project] get deployed by merging PRs into main branch. also there is **staging**, which is for UAT testing. this is also protected branch.

### Naming conventions

All branches must be named using the following conventions :

- feature/{JIRA-ticket-no}/description : use for application new features.
- bugfix/{JIRA-ticket-no}/description : use for fixing application bugs/issues before release.
- hotfix/{JIRA-ticket-no}/description : use for fixing application post-release bugs/issues.
- release/{JIRA-ticket-no}/description : use for direct release features. all release branching are protected by default.
- environment : use for creating an isolated environment for a specific feature.

examples :

- feature/IN-1/taxonomy
- bugfix/ME-1054
- hotfix/OE-308/manual-inbound
- release/cbp
- whs-inbound

Notice that sometime we drop the JIRA ticket number in release branches. also description is optional in `bugfix` and `hotfix` branches. however, avoid dropping it in feature branches.

Developers should follow the following steps :
  - Updated the `master` : `git pull origin main`
  - create feature branch : `git chekout -b feature/IN-55/buybox`
  - Develop the specified requirements
  - commit and Push the code
  - Raise a Pull request when the code meets **[Checklist]((#pr-checklist))**
  - Ask one of the pears for the review
  - Address the required review comments
  - squash commits `git rebase -i SHA`
  - After approval, merge the PR to the target branch (main/staging/uat/...)

for any further information please reach out to frontend team for support.

