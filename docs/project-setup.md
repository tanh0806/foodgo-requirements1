# GitHub Project setup

The GitHub connector used for this repo can manage files and issues, but does not expose Project creation or built-in workflow configuration. Finish these UI steps in GitHub:

1. Open the repository and choose **Projects → New project → Board**.
2. Name it **FoodGo — Requirement Management**.
3. Configure five status columns: **Backlog**, **In Analysis**, **Specified**, **In Progress**, **Done**.
4. Add issues #1–#14.
5. Open the Project's **Workflows** and enable:
   - **Auto-add to project** for issues with label `use-case`, status **Backlog**.
   - **Item closed** → move item to **Done**.
6. Create the labels listed in [labels.yml](../.github/labels.yml).

After the labels and board exist, apply labels according to each issue's kind, NEED, priority, lifecycle state, and FURPS+ classification.
