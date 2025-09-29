### Workflow summary (Cursor style)

1. **Initialize feature / product spec**
   Invoke: `@create-prd.md`
   Cursor will produce a Product Requirement Document (PRD) describing the feature you want, with sections like goal, scope, user stories, edge cases.

2. **Generate task list**
   Invoke: `@generate-tasks.md` with the PRD file name (e.g. `@MyFeature-PRD.md`)
   Cursor will produce a structured list of tasks / subtasks needed to build the feature.

3. **Execute tasks one by one under control**
   Invoke: `@process-task-list.md`
   Cursor will pick the first incomplete task, ask you to approve, generate code/changes for it, and then prompt you to approve or request edits before moving to the next.

4. **Review & iterate**
   After each task is executed, you review. If OK, reply “yes” or similar. If changes are needed, provide feedback, the agent corrects, you review again. Continue until all tasks complete.

---

## Example Cursor session

Here’s how a conversation might go in Cursor’s Agent chat:

User:

```
I want to build a “user profile image upload + crop / resize / validate” feature.  
@create-prd.md
```

Cursor returns a PRD file, e.g. `0001-prd-profile-image-upload.md`.

User:

```
Great, now break it into tasks.  
@generate-tasks.md 0001-prd-profile-image-upload.md
```

Cursor returns a numbered task list like:

```
1. Backend API endpoint for file upload  
2. Frontend form for selecting & uploading  
3. Cropping UI & validation  
4. Storage / CDN integration  
5. Unit / integration tests  
6. Error handling & fallback  
```

User:

```
Okay, start on task 1.1 (Backend API endpoint).  
@process-task-list.md
```

Cursor:

* generates the backend code/changes for task 1.1
* asks you to review
* waits for your confirmation or change request

If you say “yes”, it moves to task 1.2. If you ask “fix validation logic” it will rework just that.

---

## How to embed / configure in your Cursor environment

To make this seamless:

* Place the three md files (`create-prd.md`, `generate-tasks.md`, `process-task-list.md`) into a folder in your repo (say `/cursor-workflows/ai-dev-tasks`).
* Ensure Cursor Agent can see / load them (e.g. as part of your workspace).
* Use `@cursor-workflows/ai-dev-tasks/create-prd.md` etc. when invoking.
* Optionally, create alias commands in your Cursor config so you can just write `/create-prd`, `/gen-tasks`, `/process-tasks`, which map to those files.
* Use Cursor’s “MAX mode” or high-capability model when creating the PRD for more detail (as recommended in the original README).

---

If you like, I can generate you a **Cursor-ready “commands file”** (e.g. `.cursor/commands` or alias definitions) that wraps these steps, so you can just type `/create-prd`, `/tasks`, `/do-task` in Cursor and have them wire up to the md prompts. Would you like me to generate that for you?
