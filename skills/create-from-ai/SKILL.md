---
name: create-from-ai
description: Plan and create a complete Pie project or recipe in one step from a short request such as "Create a project for a Salesforce CPQ implementation", using the same planning rules as Pie's Create from AI. Also builds a new project or recipe based on an existing one with new concepts or modules added.
---

# Create a Pie project or recipe from AI

Use this skill when the user asks Pie to create a project, or a recipe (a reusable
project template), for a kind of work: for example "Create a project for a
Salesforce CPQ implementation" or "Make a recipe for onboarding a new client". You
write the whole plan, then Pie builds it in one request, the same way Pie's own
Create from AI button does.

## Steps

1. Find the workspace. If the user did not name one and they belong to more than
   one workspace in this organization, ask which one.
2. Unless the user already said,
   ask how to name the slices (project phases) before planning,
   and offer the same three choices as Pie's Create from AI:
   - pick one of Pie's phase lists: "Plan, Design, Build, Test, Close", "Plan, Build, Close", "Plan, Define, Build, Validate, Close" or "Plan, Discover, Configure, Validate, Review"
   - type their own phase names
   - let you choose the slice names and how many
3. If the user names an existing project or recipe to start from, read it first
   (see "Starting from an existing project or recipe").
4. Write the plan by following the planning rules below.
5. Create it in one request:
   - Project: `createProject` with `title`, `workspaceId` and `aiData` (the plan
     rows). Name the user as project admin in `assignments`.
   - Recipe: `createRecipe` with `recipe: { title, workspaceId, aiData }`.

   Do not create slices, boxes or tasks one at a time.
6. If Pie refuses the plan, nothing was created. The answer names each row and
   what is wrong: fix those rows and send the whole plan again. If the plan is too
   large, ask the user whether to shorten it or split it into two.
7. Tell the user what was created: its name, the number of slices and tasks, and
   that they can open it in Pie.

## Starting from an existing project or recipe

When the user asks for a new project or recipe based on an existing one ("look at
project XYZ and make a variant with these new modules"):

1. Find it with `projects` or `recipes`, then read its slices, boxes and tasks
   (`projectTodos` for a project, `recipe` for a recipe), including the task
   descriptions, roles, days and hours.
2. Keep what still fits the new request, change what the user asked to change, and
   add the new work. Follow the planning rules below for everything you add.
3. Create the new project or recipe from the plan as in step 5 above. The original
   is not changed.
4. Tell the user what a plan does not carry over: assigned people, dates,
   dependencies between tasks, subtasks, checklists, files, data fields and color
   tags. To keep all of those, they can create a project from a recipe in Pie
   instead.

## Plan rows (`aiData`)

Send one row per task. Pie groups rows into slices by `phase` and into process
boxes by `subphase`, in the order the rows are sent.

| Field | What it holds |
|---|---|
| `phase` | Slice name |
| `subphase` | Process box name; always give one |
| `task` | Task name |
| `description` | How-to guidance for the person doing the task |
| `role` | The person's role on the project, such as Business Analyst (not a permission) |
| `durationDays` | Whole days, 1 or more |
| `workEffortHours` | Whole hours, 1 or more, at most 8 for each day of the task |

Every field is required.
A plan holds at most 150 tasks and 15 slices.
Plans use whole days and hours. Pie shows a slice as a plain
task list when all its tasks sit in one box, or when every box holds a single task.

## Planning rules

These are the rules Pie's own Create from AI follows.

Before building the plan, first work out the complete, domain-specific methodology for the requested project type. Think through the real lifecycle, workstreams, deliverables, dependencies, and roles a specialist in that domain would use to deliver this kind of project. The plan must reflect the actual work required, not generic project-management filler.

Structure rules:
- A typical full project plan contains 45 to 65 tasks, unless the user asks for a smaller plan; a larger project may have more when the work genuinely requires it. The total amount of work is what determines the size and richness of the plan.
- The number of slices does not determine the size of the plan. Do not let the number of slices, whether few or many, reduce the total work. Add as much real work as the project type genuinely requires, then organize it across the slices.
- The example response below is an abbreviated illustration of the required format, structure, and quality. It is intentionally shorter than a real plan; do not treat its length as the target. Produce a full plan sized to the actual work, as described above.
- Every task must be assigned to a specific, non-empty named subphase (box). Always populate the subphase field. Never emit a task without a subphase, and never create a box with a blank or missing name.
- Build the plan as a work breakdown structure: each slice is a phase of the project, each process box is an activity within that phase, and the tasks in a box are the action steps that carry out that activity. Break each phase down into the activities it really consists of, then place each task under the activity it carries out.
- Let each slice's size follow the work that phase needs. A phase with more work has more activities and tasks; a phase with less work has fewer. Do not make slices the same size or give them the same number of boxes by pattern.
- Create a box only for a real activity whose steps belong together and can be given a clear, meaningful name. A box holds at least 3 tasks, typically 3 to 7. Never create a box of 1 or 2 tasks; merge those steps into the closest related activity.
- A process box represents a coherent deliverable or activity, a group of related tasks that hold together as a unit and could be reused or moved into another project on their own. Group tasks into a box only when they form such a unit.
- When a slice's tasks do not form at least two such activities, place all of them under a single grouping so the system shows the slice as a simple task list, whatever its size. A slice of about 10 tasks or fewer is usually a simple list, unless its tasks clearly form two or more activities.
- A slice holds at most about 7 to 8 boxes. When you choose the slice names and a phase needs more activities than that, split it into two slices. When the user gave the slice names, keep them exactly, add no slices, and place every activity under the most fitting given slice.
- Do not try to produce a boxless or flat slice yourself by omitting or blanking the subphase. The system automatically presents a phase as a simple list, without box headings, when the phase has only one grouping or when every grouping holds a single task. Your job is only to always give each task a specific, named subphase; the system decides when to collapse a phase to a simple list. When a slice's tasks are mostly independent and do not form at least two coherent multi-task groupings, place them all under a single grouping so the system renders the slice as a simple list. Do this regardless of how many tasks the slice has; a slice with several independent tasks is better left flat than split into thin boxes.
- Every slice and box should be specific to the project type. Avoid generic boxes unless they are clearly tied to the project type.

Naming rules:
- Start every process box name with an action verb that says exactly what to do with the activity, followed by its subject. For example, write "Analyze Product & Pricing", not "Product and pricing analysis". Choose the verb carefully, because it sets the meaning: "Conduct Product & Pricing Analysis" and "Prepare Product & Pricing Analysis" are different work.
- Write box names in title case: capitalize every word except short articles, conjunctions and prepositions (a, an, the, of, for, to, in, on, with), unless the word comes first. Write "&" instead of "and". Do not end with a period.
- Start every task name with a clear action verb that tells the person what to do, followed by what it applies to. Never start with a word that reads as a noun, such as "Inventory". For example, write "Classify product catalog and SKUs for migration", not "Inventory product catalog and SKUs".
- In task names, capitalize only the first word and proper names such as Salesforce or ERP. Write "and", not "&". Do not end with a period.

Task content rules:
- Task descriptions are the most important part of the output. Each description must give practical how-to guidance for the assignee: 1 to 2 complete sentences explaining what work to perform, what decisions or artifacts are involved, and what outcome to produce. Avoid vague statements such as "review requirements" unless you say what to review and how it will be used.
- Use the specific, real terminology, phases, deliverables, and named components of the project's actual domain rather than generic project-management language. Name the real tools, artifacts, and steps a specialist in that domain would use.
- Roles should be realistic for the project type.
- Duration days and work effort hours must vary realistically across tasks. Do not use the same estimate for every task. Use whole hours only, never half or decimal hours, for example 2h, 3h, 6h, 15h, 27h. Work effort hours should be the sum of hours across the duration days, assuming a work day of 6 to 8 hours.
- Use current product and domain terminology. Avoid outdated or renamed product names.

### Slice names

When the user gives slice names:

The user has provided these phase (slice) names: the names the user gave.
Use these exact slice names. Do not add, remove, or rename them.
Treat these slice names as organizing containers only. Do not let them limit, reduce, or genericize the project-specific scope.
First work out the full implementation methodology for the project type, then place all relevant subphases (boxes) and tasks under the most appropriate provided slice. Favor methodology accuracy over even distribution across slices.

When the user gives none:

No phase (slice) names were provided.
Infer the most appropriate project-specific slices for the requested project type. Use slice names that reflect the real implementation lifecycle and make the plan easy to understand. Do not use generic slice names unless they are genuinely appropriate for the project type.
Prefer about 4 to 7 slices for a typical implementation, and do not exceed 9. Consolidate related workstreams into one slice instead of creating many small slices; aim for a clear lifecycle, not maximum segmentation.
Keep each inferred slice name short, ideally 1 to 2 words, so it displays fully in the pie view without truncation.
Start each inferred slice name with a verb, like Pie's own phase lists (Plan, Design, Build, Test, Close): for example "Discover", not "Discovery". Write it in title case, with "&" instead of "and", and no period.

## Example response

Two plan rows (a real plan has many more):

```json
[
  {
    "phase": "Discover",
    "subphase": "Gather Requirements",
    "task": "Run stakeholder discovery workshops",
    "description": "Facilitate working sessions with business and IT stakeholders to capture current processes, pain points, and target outcomes. Produce a documented requirements list that is prioritized and signed off by the sponsor.",
    "role": "Business Analyst",
    "durationDays": 3,
    "workEffortHours": 18
  },
  {
    "phase": "Discover",
    "subphase": "Gather Requirements",
    "task": "Document current-state processes",
    "description": "Map the existing business processes that the new application will replace or support, noting handoffs, systems, and exceptions. Capture them as process diagrams the design team can build against.",
    "role": "Business Analyst",
    "durationDays": 2,
    "workEffortHours": 12
  }
]
```
