# Developer Workflow Framework for Claude Code

**A guided workflow that takes a development task from idea to review, with a person in charge at every step.**

I noticed I was repeating the same steps for every development task: understand the request, study the code, plan, build, check and write the merge request. The work was good, but repetitive. So I designed a workflow that makes those steps consistent without taking decisions away from the developer.

## How it works

```mermaid
flowchart LR
    A[Task] --> B[Plan]
    B --> C{You approve}
    C --> D[Build]
    D --> E[Check]
    E --> F{You approve fixes}
    F --> G[Prepare for review]
    G --> H[You open the merge request]
```

| Step | Command | What Claude does | What you get |
| :-- | :-- | :-- | :-- |
| 1. Plan | `/01-understand-plan` | Studies the task and the code, finds parts to reuse and lists risks | A clear plan. No files are changed |
| 2. Build | `/02-develop` | Shows the files it expects to change, waits for your approval, then builds | Code that follows the project's own standards |
| 3. Check | `/03-validate` | Reviews function, standards, security, performance and production readiness | A list of findings. Only fixes you approve are applied |
| 4. Review | `/04-prepare-review` | Writes the title, description, rollback plan and reviewer notes | A complete package for you to submit |

## What changes

| Before | After |
| :-- | :-- |
| The same steps repeated by hand for every task | One repeatable path for every task |
| Each developer prepares work differently | The same outputs at every stage |
| Merge request notes written from memory | Notes prepared from the actual changes |

I have not published measured time savings, so this page does not claim any.

## Safety rules

- Claude shows what it detected, and you can correct it.
- It asks before it changes any file.
- It never commits, pushes or opens a merge request.

The commands state these rules, and `.claude/settings.json` also blocks the usual `git commit` and `git push` commands. This is a helpful guard, not a full security boundary.

## Try it

1. Copy the `.claude` folder into your project. If you already have a `.claude/settings.json`, add the rules to it instead of replacing it.
2. Open Claude Code in that project.
3. Start with a task:

```text
/01-understand-plan Add input checks to the user sign-up form
```

4. Read the plan, then run `/02-develop`, `/03-validate` and `/04-prepare-review` in the same session.

## Files

```text
.claude/
├── settings.json
└── commands/
    ├── 01-understand-plan.md
    ├── 02-develop.md
    ├── 03-validate.md
    └── 04-prepare-review.md
```

## About this version

This is a general version of a workflow I designed at work. It contains no company or client code or data.

---

Built by [Magesh Narayanaswamy](https://github.com/Magesh09) · [LinkedIn](https://www.linkedin.com/in/magesh-n-5a7057235/)
