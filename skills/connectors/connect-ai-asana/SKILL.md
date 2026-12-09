---
name: connect-ai-asana
description: Use when querying or updating Asana data through CData Connect AI. Covers the Asana data model, the scope filters the Asana API requires, custom field columns, task templates, write procedures (sections, projects, followers, dependencies), and how to confirm a write took effect. Composes on top of the connect-ai-base skill.
license: MIT
metadata:
  author: CData Software
  version: "1.0"
  connector: Asana
  family: collaboration
---

# CData Connect AI — Asana Skill

## ⚠ Prerequisites — load these first
- [ ] connect-ai-base skill

Before proceeding, locate and read the connect-ai-base skill. If it is not available in the current environment (not loaded, not enabled, or not installed), stop immediately. Do not proceed with the task. Tell the user that the connect-ai-base skill is required and ask them to install and enable it before continuing.

This skill provides Asana-specific guidance for querying and updating Asana data through CData Connect AI. It composes on top of the `connect-ai-base` skill, which handles the discovery workflow, error recovery, SQL dialect, and query naming convention.

## Precedence

This skill replaces `getInstructions` for the Asana driver. Do not call `getInstructions` for Asana; the guidance it provides is already incorporated here. Proceed directly to schema discovery (`getTables` / `getColumns`) after identifying the Asana connection via `getCatalogs`.

## Schema

Asana is a single-schema driver. The schema name is `Asana`.

```sql
SELECT [Id], [Name] FROM [YourAsanaConnection].[Asana].[Workspaces]
```

## Query Process

### Step 1: Find the workspace, then the project or task list

Almost every Asana query needs a scope: a workspace, project, section, tag, or user task list. Start from the workspace:

```sql
SELECT [Id], [Name], [IsOrganization]
FROM [YourAsanaConnection].[Asana].[Workspaces]
```

Then find the project:

```sql
SELECT [Id], [Name], [Archived], [ItemURL]
FROM [YourAsanaConnection].[Asana].[Projects]
WHERE [WorkspaceId] = '<workspace-gid>' AND [Name] LIKE '%<project name>%'
```

For "my tasks", find the user task list (the user's My Tasks) instead:

```sql
SELECT [Id], [Name], [UserId]
FROM [YourAsanaConnection].[Asana].[UserTaskList]
WHERE [UserId] = 'me' AND [workspaceId] = '<workspace-gid>'
```

### Step 2: Query tasks with a scope filter

```sql
SELECT [Id], [Name], [AssigneeName], [DueOn], [Completed], [ItemURL]
FROM [YourAsanaConnection].[Asana].[Tasks]
WHERE [ProjectId] = '<project-gid>' AND [Completed] = 0
ORDER BY [DueOn]
LIMIT 50
```

### Step 3: Inspect columns before naming them

Run `getColumns` on the table before selecting specific columns. Column sets differ between tables in ways that are easy to guess wrong: `Tasks` has `AssigneeName` and `CreatedById` but `SubTasks` has neither `AssigneeName` nor a creator name, and the parent of a task is `Parent` on `Tasks` but `ParentTaskId` on `SubTasks`.

### Step 4: Drill into subtasks and comments

```sql
SELECT [Id], [Name], [Assignee], [DueOn], [Completed]
FROM [YourAsanaConnection].[Asana].[SubTasks]
WHERE [ParentTaskId] = '<task-gid>'

SELECT [Id], [Text], [creatorName], [CreatedAt]
FROM [YourAsanaConnection].[Asana].[Stories]
WHERE [TaskId] = '<task-gid>' AND [Type] = 'comment'
```

## Data Model

### Key Tables

| Table | What it holds |
|---|---|
| `Workspaces` | Workspaces and organizations, the top-level container |
| `Projects` | Projects, with owner, team, dates and archive state |
| `Sections` | Sections (columns or headings) inside a project |
| `Tasks` | Tasks, including every custom field as a `CF_` column |
| `SubTasks` | Subtasks of a task (`ParentTaskId`) |
| `Stories` | Comments and system activity on a task |
| `CustomFields` | Custom field definitions, types and enum options (view) |
| `TaskTemplates` | Task templates, their subtasks, followers and memberships |
| `UserTaskList` | Each user's My Tasks list per workspace (view) |
| `Users` | Users in the workspace (view) |
| `Tags`, `Teams`, `Portfolios`, `Goals`, `StatusUpdates`, `Attachments`, `TimeTrackingEntries` | Other Asana objects |
| `TaskDependencies`, `TaskDependents` | Dependency links between tasks (views) |

### Key Relationships

| Child | Join column | Parent |
|---|---|---|
| `Projects` | `WorkspaceId` | `Workspaces.Id` |
| `Sections` | `ProjectId` | `Projects.Id` |
| `Tasks` | `ProjectId`, `WorkspaceId` | `Projects.Id`, `Workspaces.Id` |
| `SubTasks` | `ParentTaskId` | `Tasks.Id` |
| `Stories` | `TaskId` | `Tasks.Id` |
| `UserTaskList` | `UserId`, `workspaceId` | `Users.Id`, `Workspaces.Id` |

## Important Columns

### Tasks
- `Id`, `Name`, `Notes` (plain text), `HtmlNotes`
- `Assignee` (user gid, writable), `AssigneeName` (read-only)
- `DueOn` (DATE), `DueAt` (TIMESTAMP), `startOn` (DATE; setting it requires `DueOn` or `DueAt` in the same write)
- `Completed` (BOOLEAN), `CompletedAt`, `CompletedByName`
- `ProjectId`, `Projects`, `WorkspaceId`
- `Memberships`: JSON array of project and section memberships. Use this to see which section a task is in.
- `SectionId`, `UserTaskListId`, `TagId`: pseudo-columns. Use them as filters. They only carry a value when the query filters on them.
- `ItemURL`: the task's link in Asana
- `CF_<Field Name>`: one column per custom field, named after the field

### SubTasks
- `Id`, `ParentTaskId`, `Name`, `Assignee`, `DueOn`, `Completed`, `Notes`
- Carries the same `CF_` columns as `Tasks`

### Stories
- `Id`, `TaskId`, `Text` (writable), `HtmlText` (read-only), `Type` (`comment` or `system`), `creatorName`, `CreatedAt`, `ResourceSubType`

### CustomFields
- `Id`, `Name`, `Type` (`text`, `enum`, `multi_enum`, `number`, `date`, `people`), `EnumOptions` (JSON array of `{gid, name, enabled}`), `ProjectId`, `WorkspaceId`

## Common Query Patterns

### Open tasks in a project, by due date
```sql
SELECT [Name], [AssigneeName], [DueOn], [ItemURL]
FROM [YourAsanaConnection].[Asana].[Tasks]
WHERE [ProjectId] = '<project-gid>' AND [Completed] = 0
ORDER BY [DueOn]
```

### The current user's open tasks
```sql
SELECT [Name], [DueOn], [AssigneeSectionName], [ItemURL]
FROM [YourAsanaConnection].[Asana].[Tasks]
WHERE [UserTaskListId] = '<user-task-list-gid>' AND [Completed] = 0
ORDER BY [DueOn]
```

### What a user finished since a date
```sql
SELECT [Name], [CompletedAt], [ItemURL]
FROM [YourAsanaConnection].[Asana].[Tasks]
WHERE [UserTaskListId] = '<user-task-list-gid>' AND [Completed] = 1
  AND [CompletedAt] >= '2026-01-01'
```

### Tasks in one section
```sql
SELECT [Id], [Name], [DueOn]
FROM [YourAsanaConnection].[Asana].[Tasks]
WHERE [SectionId] = '<section-gid>'
```

### Recent comments on several tasks
```sql
SELECT [TaskId], [Text], [creatorName], [CreatedAt]
FROM [YourAsanaConnection].[Asana].[Stories]
WHERE [TaskId] IN ('<task-gid-1>', '<task-gid-2>') AND [Type] = 'comment'
```

### Options of an enum custom field
```sql
SELECT [Id], [Name], [Type], [EnumOptions]
FROM [YourAsanaConnection].[Asana].[CustomFields]
WHERE [WorkspaceId] = '<workspace-gid>' AND [Name] = '<Field Name>'
```

### People who work in a project
```sql
SELECT DISTINCT [Assignee], [AssigneeName]
FROM [YourAsanaConnection].[Asana].[Tasks]
WHERE [ProjectId] = '<project-gid>'
```

## Stored Procedures

Use `getProcedureParameters` before calling any procedure, and pass every parameter with an `@` prefix.

| Procedure | Required parameters | What it does |
|---|---|---|
| `AddTaskToSection` | `@SectionId`, `@TaskId` | Moves a task into a section (and out of its other sections in that project). Optional `@AddBefore` / `@AddAfter`. |
| `AddProjectToTask` | `@TaskId`, `@ProjectId` | Adds the task to another project. Optional `@SectionId`. |
| `RemoveProjectsFromTask` | see `getProcedureParameters` | Removes a task from a project. |
| `InstantiateTaskFromTemplate` | `@TaskTemplateId`, `@Name` | Creates a task from a task template, with the template's subtasks, followers and description. |
| `AddFollowers` / `RemoveFollowers` | `@Id`, `@User` (user gids or emails, comma-separated), `@TableName` (`tasks` or `projects`) | Changes followers. |
| `AddDependenciesToTask` | `@TaskId`, `@Dependencies` (comma-separated task gids) | Adds dependencies (at most 15 per task). |
| `SetParentofTask` | see `getProcedureParameters` | Makes a task a subtask of another. |
| `DuplicateTask`, `DuplicateProject` | see `getProcedureParameters` | Copies a task or project. |
| `DownloadAttachment` | `@AttachmentId` or `@TaskId` | Returns attachment content. In Connect AI, omit `@FileStream` and read the base64 `FileData` output. |

### InstantiateTaskFromTemplate runs as a job

Asana creates the task asynchronously. If the output carries a job or pending status instead of the new task, find the task by its exact `Name` in the template's project (with a recent `CreatedAt`) and wait until its subtasks read back before writing to it.

The template sets subtasks and followers but not the assignee, dates, or custom field values. Set those with an UPDATE afterwards.

## Write Operations

Follow the base skill's write rules: show the user the exact change, use parameters, write one row first, and read the result back.

### Create a task
```sql
INSERT INTO [YourAsanaConnection].[Asana].[Tasks]
  ([Name], [Assignee], [ProjectId], [WorkspaceId], [DueOn], [Notes])
VALUES (@name, @assignee, @project, @workspace, @due, @notes)
```
Pass `parameterTypes` such as `{"@due": "DATE"}`. The insert returns the new `Id`. A new task lands at the top of the project; move it with `AddTaskToSection`.

### Update a task
```sql
UPDATE [YourAsanaConnection].[Asana].[Tasks]
SET [DueOn] = @due, [CF_<Field Name>] = @value
WHERE [Id] = @id
```
Mark a task done with `[Completed] = 1`. To replace `Notes`, read the current text first and edit it; other people add to it.

### Add a comment
```sql
INSERT INTO [YourAsanaConnection].[Asana].[Stories] ([TaskId], [Text])
VALUES (@task, @text)
```
`HtmlText` is read-only, so comments are plain text. To point at a person, include their Asana profile URL in the text.

### Add a subtask
```sql
INSERT INTO [YourAsanaConnection].[Asana].[SubTasks] ([ParentTaskId], [Name], [Notes])
VALUES (@parent, @name, @notes)
```
Asana puts each new subtask at the top of the list, so insert several in reverse order to keep them in sequence.

If write operations are blocked, the Connect AI connection may not have write access enabled. Guide the user to their Connect AI connection settings.

## Asana-Specific Conventions

- **Always pass a scope filter on `Tasks`.** The Asana API needs a workspace, project, section, tag, or user task list. An `Assignee` filter on its own fails with `You should specify one of workspace, project, tag, section, user_task_list`. A query with no scope at all reads every project in the workspace and can time out. Use `ProjectId`, `SectionId`, `TagId`, or `UserTaskListId`; for a user's tasks, use their `UserTaskListId`.
- **Don't put a `LIKE` filter on `Users`.** A `Name LIKE` filter fails with `no protocol: <workspace-gid>`. List users unfiltered (or by `WorkspaceId` alone) and match names in the result, or get assignee gids from `SELECT DISTINCT [Assignee], [AssigneeName]` on a project's tasks.
- **Custom field columns are `CF_<Field Name>`**, with the field's exact name, spaces and punctuation included: `[CF_Priority]`, `[CF_Story Points]`. When two fields in the workspace share a name, the later ones get a numeric suffix (`CF_Priority_1`, `CF_Priority_2`). Check which column holds the field you want by reading a task you know has a value set.
- **Write enum values byte-exact.** Copy the option `name` from `CustomFields.EnumOptions`, including any trailing spaces. A value that doesn't match an option can be ignored: the UPDATE reports "Rows affected: 1" and the field stays empty. "Rows affected" is not proof of a write. Read every field you wrote back and compare it with what you sent.
- **Multi-enum fields take option names joined with `, `** and read back the same way. An option whose name itself contains a comma can't be written this way (the write fails with `multi_enum_values: [0]: Object cannot be null`). Set those options in the Asana UI.
- **New or renamed custom fields need a metadata refresh.** A field added or renamed in Asana stays invisible to the connection (SELECT and UPDATE fail with "Invalid column name") until its metadata cache refreshes. Run `executeProcedure` with `SYS_CLEARMETADATACACHE` (no parameters) on the Asana schema, then confirm the column with `getColumns` (`columnName` = `CF_%`).
- **`SectionId` is a filter, not a field.** Reading a task by `Id` returns `SectionId` empty. To check which section a task is in after `AddTaskToSection`, read `Memberships`.
- **Completing a task can change other fields.** Some boards use rules or a status field that changes when a task is marked complete. Read the task back after completing it.
- **IDs are strings.** Asana gids are long numeric strings; quote them or pass them as VARCHAR parameters.
- **Booleans are 1/0** in filters and writes: `[Completed] = 0`.
