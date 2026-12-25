
# DevOps Assignment 1
## CI/CD with GitHub Actions

### Student Information
- **Name:** Muqaddas Aslam
- **Roll Number:** SE241016
- **Course:** DevOps
- **Assignment:** Assignment 1 – CI/CD with GitHub Actions

---

## 1. Assignment Overview

The purpose of this assignment is to implement and demonstrate a Continuous Integration (CI) pipeline using GitHub Actions.

The pipeline automatically starts whenever code is pushed to the `main` branch.

This assignment demonstrates:
- Creating a GitHub repository.
- Configuring GitHub Actions.
- Creating a CI/CD workflow.
- Automatically triggering a pipeline after pushing code.
- Verifying successful workflow execution.
- Demonstrating that changes pushed to another branch do not trigger the pipeline.

**Note:** Docker is not required for this assignment.

---

## 2. What is CI/CD?

CI/CD stands for Continuous Integration and Continuous Delivery/Deployment.

**Continuous Integration (CI):**
Automatically checks code whenever developers push changes to the repository.

**Continuous Delivery/Deployment (CD):**
Automates the process of preparing or delivering software.

In this assignment, the focus is on Continuous Integration through GitHub Actions.

---

## 3. What is GitHub Actions?

GitHub Actions is an automation platform built into GitHub.

It allows developers to automate tasks such as:
- Checking project files.
- Running tests.
- Building applications.
- Deploying applications.

The workflow runs on GitHub-hosted runners, so the pipeline does not need to run manually on the local computer.

---

## 4. Project Structure

```text
SE241016-MuqaddasAslam/
│
├── .github/
│   └── workflows/
│       └── main.yml
│
├── index.html
│
└── README.md
```

**main.yml:** Defines the GitHub Actions workflow.

**index.html:** Contains the sample project webpage.

**README.md:** Explains the assignment and implementation.

---

## 5. Understanding the Workflow

The workflow file is located at:

`.github/workflows/main.yml`

It contains three important sections:

### WHEN – on:
Defines when the pipeline should execute.

In this assignment, the workflow triggers only when code is pushed to the `main` branch.

### WHAT – jobs:
Defines the jobs that GitHub Actions must execute.

The job uses `ubuntu-latest`, which provides a GitHub-hosted Ubuntu environment.

### HOW – steps:
Defines the individual actions performed by the pipeline.

The steps include:
1. Checking out the repository code.
2. Verifying that the project files exist.
3. Displaying a successful validation message.

---

## 6. Workflow Execution

The pipeline follows this sequence:

1. Developer changes project code.
2. Developer pushes changes to GitHub.
3. GitHub detects the push to `main`.
4. GitHub Actions automatically starts the workflow.
5. The Ubuntu runner executes the defined steps.
6. Successful steps display green checkmarks.

No manual workflow execution is required.

---

## 7. Assignment Tasks

### Task 1 – Create GitHub Repository
Created a GitHub repository named `SE241016-MuqaddasAslam` and pushed the project files to the `main` branch.

### Task 2 – Create GitHub Actions Workflow
Created `.github/workflows/main.yml` with a push trigger restricted to the `main` branch.

### Task 3 – Verify First Pipeline Run
Pushed the workflow file and verified that GitHub Actions started automatically. All workflow steps completed successfully.

### Task 4 – Verify Automatic Execution After Code Changes
Modified `index.html` and added the student's name. Pushed the changes to `main` and verified that a second workflow run started automatically.

### Task 5 – Verify Branch Restriction
Created a branch named `test`, made a change, and pushed it to GitHub. No new workflow run was triggered because the workflow is configured to run only on pushes to `main`.

---

## 8. Expected Results

| Task | Expected Result |
|---|---|
| Task 1 | Repository created and project pushed |
| Task 2 | Workflow file created |
| Task 3 | First successful workflow run |
| Task 4 | Second automatic workflow run |
| Task 5 | No workflow run for test branch |

---

## 9. Conclusion

This assignment demonstrates how GitHub Actions automates Continuous Integration.

The workflow successfully executes when code is pushed to the `main` branch. Changes made to the project trigger a new workflow automatically, while changes pushed to the `test` branch do not trigger the pipeline.

This confirms that the branch-specific CI workflow is configured correctly.
