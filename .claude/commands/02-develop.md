---
description: Step 2 of 4. Build the approved plan after the developer confirms
argument-hint: [optional notes or changes to the plan]
---

# Develop

Notes from the developer: $ARGUMENTS

Build the approved plan from step 1.

## 1. Check the plan

If there is no approved plan in this session, stop and suggest running `/01-understand-plan`.

## 2. Show what you will do

Before changing anything, show:

- the technologies involved
- any special knowledge needed, such as cloud, database, front end or security
- your approach, in a few lines
- every file you expect to create, change or delete, with the reason

## 3. Wait for approval

Ask the developer to confirm. Do not change any file until they clearly say yes.

## 4. Build

- Follow the plan and the project's own standards.
- Reuse existing code where the plan says so.
- Keep the change as small as the task allows.
- Add or update tests where the project has them.
- If you need to go beyond the approved list of files, stop and ask first.

## 5. Report

List what changed in each file, anything that differs from the plan, and anything left undone.

Never commit or push. Suggest running `/03-validate`.
