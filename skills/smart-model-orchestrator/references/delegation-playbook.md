# Assignment playbook

Use this template when a handoff needs more structure. Include only fields useful to the assignment.

```text
Task: <one bounded objective>
Context: <necessary files, symbols, interfaces, or evidence>
Ownership: <explicit edit paths, or READ-ONLY>
Constraints: <user requirements and shared dependencies>
Checks: <relevant verification and completion condition>
Return: <result, file/line evidence, actual check results, and blockers>
```

For a large evidence collection task, request a concise account of relevant paths and facts; keep raw logs outside the main conversation when practical.

For independent implementation areas, establish shared interfaces first and assign disjoint files. If both workers need a shared file, let the parent own that edit or sequence the work. A reviewer should inspect a stable candidate after implementation; separate read-only investigations can run together.

For a visual issue, provide the actual screenshot or a supported way to inspect the UI. Ask for evidence and verification steps; model selection alone does not supply browser or desktop access.

For recovery, distinguish missing information from unavailable capabilities. A narrow follow-up can resolve the former. Use a supported alternative or the parent for the latter, without changing persistent settings. Inspect partial edits before integrating or reassigning work.
