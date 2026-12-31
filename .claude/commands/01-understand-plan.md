---
description: Step 1 of 4. Study a task and prepare a plan without changing any files
argument-hint: [task description]
---

# Understand and plan

Task: $ARGUMENTS

Prepare a plan for this task. Do not create, edit or delete any file in this step.

## 1. Show what you detected

Find and show:

- the repository and its main technologies
- the current branch
- the task, in your own words

If the task is empty or unclear, ask for it and stop. Ask the developer to correct anything you detected wrongly.

## 2. Study the code

- Find the files and components this task touches.
- Find existing code that can be reused.
- Note the project's own standards: structure, naming, tests and error handling.

Name real files and paths. If you are unsure about something, say so. Do not guess.

## 3. Write the plan

Use these headings:

- **Goal:** what will be different when this is done
- **Code to reuse:** what already exists and where
- **Impact:** which parts of the system may be affected
- **Risks:** what could go wrong and how to lower the risk
- **Steps:** the changes, in order
- **How to check it:** the tests and checks to run
- **Open questions:** anything the developer must decide

## 4. Stop

Ask the developer to approve or change the plan. Then suggest running `/02-develop`.
