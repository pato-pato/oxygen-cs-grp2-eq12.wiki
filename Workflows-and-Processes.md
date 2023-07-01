# Kanban
## Columns

We have chose the following columns for the Kanban board to track our progress for this project:

### Backlog
This column is where you capture all the issues that need to be addressed in the future. It serves as a repository for all the work that has been identified but has not yet been prioritized or assigned.

### ToDo
The ToDo column is where you move the items from the backlog that are ready to be worked on. These are the tasks that have been prioritized and are next in line for execution. 

### In Progress
This column represents the tasks that are actively being worked on by team members. This column provides visibility into ongoing work and helps team members understand who is working on what.

### OnHold
The OnHold column is used to indicate tasks or work items that are temporarily paused or delayed. It may be due to dependencies on external factors, waiting for feedback, or other reasons. This column helps identify and track items that are not progressing at the moment, and helps bring visibility to possible blockers.

### QA
The QA (Quality Assurance) column is where the completed work items are moved for testing and validation. This column is used to denote tasks that have been developed but are awaiting review before being considered complete. It helps ensure that the work meets the required standards and is ready for deployment or release.

### Done
The Done column represents the completed or finished tasks. When a work item has been reviewed, tested, and approved, it is moved to the Done column. This column provides a clear view of the work that has been accomplished and serves as a measure of progress for the team.

## Workflows

We are using Github Workflows in this project. A workflow will change the status of an issue on the Kanban board once a certain trigger occurs on that issue. We are using the following workflows in this repository 

| Trigger| Sets Status To |
| ----------- | ----------- |
| Issue added to project| Backlog |
| Item reopened| ToDo |
| Item closed| Done |
| Code changes requested| ToDo |
| Code review approved | Done |
| Pull request merged| Done |

The chosen workflows for this project were selected based on their alignment with the project's development and issue tracking processes. Using these workflows allows us to have little need to manually move the issues between columns on the board. However, some instances still require it. Also, they respect our [Branching](https://github.com/pato-pato/OxgenOS-Eq12-E23/wiki/Workflows-and-Processes#branching) and [Pull Request ](https://github.com/pato-pato/OxgenOS-Eq12-E23/wiki/Workflows-and-Processes#managing-pull-requests) Guidelines

# Branching

## Branching guidelines

When starting to work on an issue, we create a branch from the `main` branch. We use the following naming convention for our branches:

`<Issue #>-<Issue Description>`

For example:

`8-Implémenter-Nombre-de-tâches-actives-pour-une-colonne-donnée`

To facilitate in this, from the issues page you are working on, you can click on `Create a branch for this issue or link a pull request.` located on the bottom right-hand side of the issues page.

Once the issue is considered Done (After pull request approval), we merge the branch back into the `main` branch. We ensure that there is no merge conflicts before merging into the `main` branch.

After merging, the branch shall be deleted by the developer who fulfilled the merge.

# Managing Pull Requests
## Pull Request Template

When creating a pull request, a template is used to gather information on the nature of the pull request, as well as ensure that certain actions have been performed by the developer before making the pull request.

Description: In this section, you should add a detailed description of the changes made. It's important to clearly explain what your code does, the problems it addresses, or the new features it introduces. This description helps other developers quickly understand the purpose of your contribution.

Change Type: You need to indicate the type of change made in your PR. It can be a bug fix or a new feature. This helps quickly categorize the type of modification being made.

How was it tested?: In this section, you should explain how you tested your changes. You can provide details about the test configurations used, the automated or manual testing tools you utilized, and the test results. This allows other developers to verify that your changes have been adequately tested and understand how to reproduce the tests.

Test Configuration: You can provide details about the specific configuration used for testing, such as software versions, specific settings, dependencies, etc. This ensures that the tests are reproducible and facilitates collaboration among developers.

Checklist: This section contains a list of checks to ensure that your code is of quality and adheres to project standards. You should tick off each item on the list once you have completed the corresponding checks. List items may include following project style guidelines, self-code review, adding explanatory comments, updating documentation, adding tests, etc. This checklist ensures that your contribution follows best practices and is well-documented.



