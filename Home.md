Pic2Story wiki

## Sample issue creation flow
Please, try to add a new issue before creating a new branch. There are two ways of creating new issues:

### Method 1
1. Find a project your task belongs to,
2. You will be transferred to a kanban board with `To do`, `In progress` and `Done` columns,
3. Click `+` button at the `To do` column and add a note,
4. Click `...` next (right-hand side) to your note and chose `Convert to issue`,
5. Provide `Title` and `Body`; make sure `Title` is concise since it will be used partially as the name of the new branch,
6. Click the newly created issue,
7. Choose the `Assignee(s)` to the task, use `Labels` as a high-level overview of the nature of the issue, `Milestone` is being used in order to track progress for a Sprint in the Scrum methodology (due date of a certain set of projects, tasks)

### Method 2
Instead of going to the `Projects` tab, one should choose the `Issues` instead and click `New issue`. Steps 5-7 apply in this method respectively. One should; however, remember to choose a project which the issue is relevant to.

In either of the methods please ensure that issue is being moved to the `In progress` column, once you start working on the task. The process should be automatic based on commits but just ensure it. If it has not moved - please, move it by dragging on a left mouse click.

## Branch naming convention
Each task should have its separate branch, branching off from the `master` branch.
1. Go to the `Code` tab,
2. Click on the drop-down menu on the top-left side below the `Code` tab,
3. Type the name of a new branch - name of the branch should have a correct format: `<P2S><issue id>-<Beginning of the name of issue>-...-<End of the name of issue>`, e.g. `P2S1-Setup-Project-Structure`.

## Merging a branch to master (Pull Requests, code review)
Each issue in form of a branch should be matched and reviewed against the `master` branch. 
1. Choose the `Pull requests` tab and `Create pull request` respectively,
2. Choose a branch to be merged to the `master`,
3. Wait for the code review from other team members before merging the branch,
4. Feel free to put comments about any part of the code or ideas regarding it,
5. When the code has been reviewed and fixed by the `Assignee`, the `Pull Request` is ready to be closed, the branch is ready to be merged and the issue - to be closed.

## Optionally
If possible, try to make a linear history (`git rebase`, `git cherry-pick` might be useful) before merging a branch to the `master` for clarity.