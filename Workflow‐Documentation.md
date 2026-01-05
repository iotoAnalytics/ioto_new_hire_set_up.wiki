# Workflow

Our main tools for managing workflow are the [Github Project Board](https://dev.azure.com/IOTO-International/Goverlytics/_boards/board/t/Goverlytics%20Team/Stories) and pull requests on AWS CodeCommit.

## Developers

### Kanban

All (non-trivial) work items start as stories on the project board. When creating a new story, make sure to add a name, description, and acceptance criteria (if you know exactly what needs to be done at the time of writing). Assign the story a state of *Triage*. At a product meeting, it's priority will be discussed and it may be inserted in the product backlog accordingly.

When you have no in-progress work items on the project board, look to assign yourself the highest-priority work item within your skillset. Work items in the **New** state should be sorted, with higher priorities at the top.

Kanban Story States:

- **Triage:** Initial work items that have yet to be assigned a priority. Newly created work items should be given this state.
- **New:** New work items that are ready to be worked. Grab tasks from here!
- **Active:**
    - **Doing:** Work items that are currently being worked on.
    - **Done:** Work items that are done, but are pending review.
- **Paused:** Work items that have been paused in order to work on a more pressing task. In an ideal world, this is always empty.
- **Complete:** Work items that have been completed and passed the review stage.
- **Removed:** Work items that we have decided not to work on.
    - Not visible as a column on the project board, but you can move work items to this state. Work items in this state are also removed from the product backlog.

#### Pull Requests

When starting a task/issue, `git pull` to update the your main branch, and then create a new branch _for your task_ with `git checkout -b <branch_name>`. Create a pull request into `main` on GitHub. The pipeline for the repository will automatically run linting and unit tests when your pull request is created. If any errors occur in linting or testing, then they must be fixed before you are able to merge back into main.

After creating your pull request, link it to your assigned issue and assign 2 reviewers to your pull request. If your pull request is a blocker for yourself or someone else, please write **[Blocker]** in the title.

Please review pull requests at least once per day. If a pull request is a **[Blocker]**, try to review it as soon as possible.

### Scrum Standups

Scrum standups take place four times per week, on Monday and Thursday 9:00am with a scrum reflection standup on Friday at 9:30am. One person in each standup should fill each of the following roles:

- **Scrum Master:** The Scrum Master's only job is to ensure that the conversation is flowing, and that each team member can do their individual standup and contribute to the conversation. The Scrum Master's role is not to take over the conversation. When the team is functional, the scrum master is simply another team member.


Everyone, including the Scrum Master, should provide an individual stand-up. This includes the following:

1. What they have done since the last stand-up. This will likely include project board work items and pull requests.
2. What they are currently working on.
3. Any impediments or blockers. (Impediments are issues that slow development, such as an extra, messy step required to connect to an API or test. Blockers are issues that halt development, such as a bug that entirely prevents development or testing.)

## Management

There are two types of recurring meetings: *Product* meetings and *Scrum* standups. Scrum standups have been explained above.

### Product

Product meetings involve the Product Owner, Product Manager and Scrum Master, since these roles have a responsibility to drive the project from an organisational perspective. The philosophy here is that developers should not have to context switch more than necessary. In Product meetings, we take a look at stories in the *Triage* state on our kanban board and decide whether or not they should be done. If they are to be done, we slot them into the product backlog based on priority.