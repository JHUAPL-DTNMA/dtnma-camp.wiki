This page defines the workflow for development, i.e. branch naming conventions, ticket workflow, labeling, etc.

# Branches

Standard convention for **development** branches is to branch off the `apl-fy24` branch which is the primary development branch for the repository, the merging of this branch will mark a new release. For user/developer docs, you can branch off `main` to encourage these documentation updates to be merged more immediately. Naming of branches should be `<issue number>-<short description related to issue title>`. Also, it is important to be aware of what remote(s) you are pulling from and pushing to, do not make the mistake of trying to push/pull from the archived ANMS repositories, such as anms-ace. 

# Pull requests

Some of the PR workflow is already enforced by Github rules, such as when a PR can be merged or deleting the merge source branch. One convention not (yet) enforced is that there should be a single assignee for a PR who will manage it through review and merging. Ideally, this single assignee is the one who created the PR and did the development work for the PR, so it should be their duty to solicit reviews, answer questions, and try to get it merged in a timely manner. This will help us avoid PRs staying un-merged indefinitely.  

# Source Labeling

When creating a new ticket, one of the following labels should be applied to distinguish the source and purpose of the ticket:

`bug`:
Used to indicate that the ticket represents a misbehavior of the software or the inability to achieve a specific goal that is a system requirement.
Any behavior that results in loss of user-input data, including lack of user acknowledgement, can be considered a bug.
A behavior which is unexpected but correct is considered an _enhancement_.

`enhancement`:
Used to indicate that the ticket represents a desired improvement of the software

'sustainment':
Used to indicate that the ticket represents a sustainment activity, such as updating external library versions or operating system base images.
These are different than `enhancement` tickets because they are typically related to infrastructure and not user-visible changes.

`documentation`:
Used to indicate that the ticket represents a deviation of actual behavior from internally-documented behavior.


## Feedback Labels

For tickets which are not assigned to a release milestone, or when tickets need additional reporter feedback, the following labels can be applied:

`question`:
Used to indicate that the reporter needs to answer a question in the ticket comment before more work can be done on the issue.
`help wanted`:
Used to indicate that the developer attention is needed to analyze some detail in the ticket before more work can be done on the issue.

# Closure Disposition Labels

One of the following labels are applied when the ticket is closed:
`duplicate`:
This means the ticket is reporting an identical behavior or misbehavior to another ticket.
Higher-numbered tickets are always the duplicate of the lower-numbered original ticket.
The original ticket is linked-to for reference in a comment on the duplicate.
`invalid`:
This means that the reported misbehavior was not due to a software problem, but possibly an environmental or configuration issue.
`wontfix`:
This means that the reported misbehavior is a valid bug, but that a decision has been made to not address the issue.
The ticket may be reopened at a later time or left closed.

## Milestone

Separate from labels on a ticket, there is a single milestone field which can be used to assign a ticket to a specific planned release milestone.
When a ticket is assigned to a milestone, that means that work is expected to be done for that issue to be resolved for that release. 

## Assignees

Once a ticket has been accepted into a milestone, a developer is assigned to the ticket to make changes.
Any ticket assigned to a milestone but without an assignee is in the backlog for that milestone.
After adding assignees and work begins, the project status will change to "In Progress" and the assignee is the person currently working the ticket.

## Project Status

All of the tickets are marked for the [DTNMA Project](https://github.com/orgs/JHUAPL-DTNMA/projects/1/views/1) to allow status views on the work.
When tickets are first added to a milestone, their status begins as "Todo".
Once work begins on the ticket its status changes to "In Progress".
Finally, when work is completed (but not necessarily verified) its status changes to "Done".

Testing activities at the tail end of a release cycle can be used to add comments about the verification of a ticket and may move the status back to "Todo" if more work is needed.