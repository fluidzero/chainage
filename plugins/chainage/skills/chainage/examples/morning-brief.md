# Example: morning site brief (engineer)

**Person:** What's on my plate today?

**Calls**

```
get_overview({})
→ me: { name: "R. Kulkarni", role: "ENGINEER", organization: "ABC Infra" },
  agent_access: "write",
  projects: [{ project_id: "p_7f…", code: "SH-30", name: "SH-30 Widening", mine: true }],
  projects_total: 1,
  needs_me: { to_test: 3, to_decide: 0, rejected: 0, overdue: 1 }

list_my_work({ project_id: "p_7f…" })
→ to_test: { total: 3, cursor: null, items: [
    { seq: 360, display_id: "ABC/SH-30/HYW/360", status: "RAISED", layer: "EW", side: "RHS",
      from: 131000, to: 131200, assignee: "R. Kulkarni", deadline: "2026-12-18T12:00:00Z", overdue: false },
    { seq: 357, display_id: "ABC/SH-30/HYW/357", status: "RAISED", layer: "GSB", side: "RHS",
      from: 130520, to: 130800, assignee: "R. Kulkarni", deadline: "2026-12-17T12:00:00Z", overdue: false },
    { seq: 351, display_id: "ABC/SH-30/HYW/351", status: "IN_TESTING", layer: "GSB", side: "LHS",
      from: 128200, to: 128400, assignee: "R. Kulkarni", deadline: "2026-12-16T12:00:00Z", overdue: true } ] },
  to_decide: { total: 0, items: [], cursor: null },
  rejected: { total: 0, items: [], cursor: null }
```

**Answer**

Three inspections are waiting on you on SH-30.

- **Overdue:** 351, GSB LHS 128+200 → 128+400, was due yesterday at 17:30. It is in
  testing: some evidence is in.
- **Due today 17:30:** 357, GSB RHS 130+520 → 130+800, not started.
- **Due tomorrow 17:30:** 360, EW RHS 131+000 → 131+200, not started.

Want me to open 351 and see which test it is still waiting on?

**Person:** Yes.

```
get_inspection({ project_id: "p_7f…", seq: 351 })
→ status: "IN_TESTING",
  evidence: { waiting_on: ["Field Compaction (FDD)"], have: 1, of: 2, failed: [],
    text: "Waiting on Field Compaction (FDD); it submits itself when that has evidence." }
```

**Answer:** 351 has Atterbergs Limit in and waits on Field Compaction (FDD); it
submits itself to the approver as soon as that has evidence. The density sheet is
uploaded on the inspection in the Chainage app.
