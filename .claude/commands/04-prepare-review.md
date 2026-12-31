---
description: Step 4 of 4. Prepare the merge request text for the developer to submit
argument-hint: [optional ticket number or target branch]
---

# Prepare for review

Extra details: $ARGUMENTS

Write a complete merge request package from the real changes. Do not change any project file in this step.

## 1. Check it is ready

Read the current changes. If there are must-fix findings still open, or no checks were run, say so first and ask whether to continue.

## 2. Write the package

Give the developer text they can copy:

- **Title:** short and specific
- **Description:** what changed and why
- **Implementation summary:** the main changes, by file or area
- **Validation summary:** the checks that were run and their real results
- **Deployment notes:** settings, order of steps and anything to watch
- **Rollback plan:** how to undo the change safely
- **Reviewer notes:** where to look closely, and known limits

Describe only what is in the changes. If something was not tested, write that it was not tested. Leave out passwords, keys and private data.

## 3. Hand over

Ask the developer to read the package and submit it themselves. Never commit, push or open a merge request.
