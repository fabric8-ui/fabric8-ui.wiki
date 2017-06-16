## Issue Labels
The fabric8 project relies heavily on issue labels as a way to communicate status and responsibility.

### Issue Types
| Label        | Description
| ------------ |-------------
| `kind/bug`| Outline of a bug - must adhere to the bug report template. If a bug is identified during a question investigation a new issue can be created for the bug and the question closed. Cannot overlap with "user-story", "question", "enhancement", "epic", "task" or "docs".
| `kind/docs`| A work item tied to documentation.  Cannot overlap with "user-story", "question", "enhancement", "bug", "epic" or "task".
| `kind/enhancement`| A feature request - must adhere to the feature request template. Cannot overlap with "user-story", "question", "bug", "epic", "task" or "docs".
| `kind/epic`| A long-lived, PM-driven feature request. Must include a checklist of items that must be completed, which can reference enhancements or bugs.  Cannot overlap with "user-story", "question", "enhancement", "bug", "task" or "docs".
| `kind/planning`| Issues that are forward looking and useful for Planning.  Can overlap.
| `kind/question`| Questions that haven't been identified as being feature requests or bugs.  Cannot overlap with "user-story", "enhancement", "bug", "epic", "task" or "docs".
| `kind/task`| Internal things, technical debt, and to-do tasks to be performed. Cannot overlap with "user-story", "question", "enhancement", "bug", "epic" or "docs".
| `kind/user-story`| A feature request from the users point of view. User Stories make up Epics Must include a checklist of items that must be completed, which can reference enhancements or bugs.  Cannot overlap with "epic", "question", "enhancement", "bug", "task" or "docs".
||
| **Bug Severities**| _________________________________________________________________________ |
| `severity/blocker`| Causes system to crash and be non-recoverable or prevents developers from working on code.  Must be resolved immediately. Can only be applied to `kind/bugs`.
| `severity/P1`| Has a major impact to usage or development of the system. Issues / PRs with P1 status should be prioritized during sprint planning. Can be applied to all kinds of issues. Not all issues need a severity. If an enhancement or bug will take >1 sprint to address consider using the `roadmap/*` labels instead.
| `severity/P2`| Has a minor but important impact to the usage or development of the system. Should be considered when planning sprints. Can be applied to all kinds of issues. Not all issues need a severity. If an enhancement or bug will take >1 sprint to address consider using the `roadmap/*` labels instead.
||
| **Issue Level**| _________________________________________________________________________ |
| `level/beginner` | A relatively easy issue that's well suited to being addressed by a pull request from the community.
| `level/intermediate` | A more advanced issue that is open to a pull request from a community member with more experience.
| `level/advanced` | A challenging issue that is complicated and needs help from a community member with domain experience.
||
| **Dev Open Issue Status**| _________________________________________________________________________ |
| `status/analyzing` | An issue has been proposed and it is currently being analyzed for effort and implementation approach. Cannot overlap with “blocked”, “code-review”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/blocked` | Issue that can’t be moved forward. Must include a comment on the reason for the blockage. If it’s blocked because it depends on another issue then it should include a link to the issue it depends on.Cannot overlap with "analyzing", “code-review”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/code-review` | This issue has a pull request posted for it and is awaiting code review completion by the community.  Cannot overlap with "analyzing", “blocked”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/duplicate` | This issue has a pull request posted for it and is awaiting code review completion by the community.  Cannot overlap with "analyzing", “blocked”, “code-review”, “help-wanted”, “in-progress”, “info-needed”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/help-wanted` | An issue that is a good entry point for new contributors. It has had its specification reviewed and confirmed. Waiting for an engineer to accept the issue and take it into active development.  Cannot overlap with "analyzing", “blocked”, “code-review”, "duplicate", “in-progress”, “info-needed”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/in-progress` | This issue has been taken by an engineer and is under active development. Cannot overlap with "analyzing", “blocked”, “code-review”, "duplicate", “help-wanted”, “info-needed”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/info-needed` | More information is needed before the issue can move into the “analyzing” state for engineering. Cannot overlap with "analyzing", “blocked”, “code-review”, "duplicate", “help-wanted”, “in-progress”, “invalid”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/invalid` | This issue does not appear to be valid, it needs to be reevaluated, rewritten and confirmed or closed. Cannot overlap with "analyzing", “blocked”, “code-review”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “open-for-dev”, “pending-merge”, or "wontfix".
| `status/open-for-dev` | An issue has had its specification reviewed and confirmed. Waiting for an engineer to accept the issue and take it into active development.  Cannot overlap with "analyzing", “blocked”, “code-review”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “invalid”, “pending-merge”, or "wontfix".
| `status/pending-merge` | This issue has completed development and awaiting authorization to be merged into master. Sometimes issues can be completed, but are placed on hold to merge in"analyzing", “blocked”, “code-review”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “invalid”, “open-for-dev”, or "wontfix". Issues with a `pending-merge` label need to reference the PR(s) that are pending.
| `status/wontfix` | This issue will not be worked or fixed, it needs to be reevaluated, rewritten and confirmed or closed. Cannot overlap with "analyzing", “blocked”, “code-review”, "duplicate", “help-wanted”, “in-progress”, “info-needed”, “invalid”, “open-for-dev”, or “pending-merge".
||
| **Dev Open Pull Request Status**| _________________________________________________________________________ |
| `status/work-in-progress` | This PR is not ready to be merged. There is additional testing, development or input required.
| `status/merge-ready` | All reviews have been finalized. The PR can be merged into master if merges are being accepted according to sprint or milestone plan.
||
| **Roadmap labels**| _________________________________________________________________________ |
| `roadmap/this-RT` | A large scale feature or bug fix that is scheduled to be addressed in the current release train.
| `roadmap/next-RT` | A large scale feature or bug fix that is scheduled to be addressed in the next release train.
||
| **Sprint labels**| _________________________________________________________________________ |
| `sprint/current-sprint` | Issue is being worked in the current sprint.
| `sprint/next-sprint` | Issue is planned to be worked in the next sprint.
||
| **Team Assignments**| _________________________________________________________________________ |
| `area/analytics` | Issue related to analytics.
| `area/app-wizard` | Issue related to the app-wizard.
| `area/auth` | Issue related to auth and login.
| `area/dashboard` | Issue related to dashboards.
| `area/extensibility` | Issue related to extensibility.
| `area/navigation` | Issue related to the navigation.
| `area/pipelines` | Issue related to pipelines.
| `area/planner` | Issue related to the planner.
| **Pull Request Target**| _________________________________________________________________________ |
| `target/branch` | Indicates that a PR will be merged into a branch other than master. When merging to master branch `target/` label should not be used as it is an assume default target for most PRs.

