---
description: Step 3 of 4. Check the work and list what needs to be fixed
argument-hint: [optional area to focus on]
---

# Validate

Focus area, if any: $ARGUMENTS

Check whether the current changes are ready for review. Do not change any file until the developer approves a fix.

## 1. Look at the real changes

Read the current changes, including new files. Compare them with the approved plan, if there is one in this session.

## 2. Check each area

- **Function:** does it do what the task asked, including unusual inputs and failures?
- **Standards:** does it match the project's structure, naming and style?
- **Security:** are there exposed secrets, unsafe inputs or permissions that are too wide?
- **Performance:** is there slow, repeated or wasteful work?
- **Infrastructure:** are configuration, permissions and deployment files correct, if they changed?
- **Production readiness:** are errors, logs, monitoring and rollback covered?

Run the project's existing tests and checks where you can. Show the real result. If you could not run something, say so.

## 3. Report

For each finding give:

- how serious it is: must fix, should fix or optional
- the file and line
- what is wrong and why it matters
- the fix you suggest

If an area has no problems, say what you checked. Do not invent findings.

## 4. Fix only what is approved

Ask which fixes to apply. Apply only those, then check the changed parts again.

Never commit or push. When the must-fix items are done, suggest running `/04-prepare-review`.
