# Example: raise an inspection (QS)

**Person:** Raise an RFI for GSB right side 12+305 to 12+500, give it to Ravi.

**Calls**

```
get_overview({})
→ me: { role: "QS" }, agent_access: "write",
  projects: [{ project_id: "p_2c…", code: "NH-48", mine: true }]

get_project({ project_id: "p_2c…" })
→ timezone: "Asia/Kolkata", road: { start: 10000, end: 24000, cell_size: 10 },
  layers: [{ code: "EW" }, { code: "GSB" }, { code: "DLC" }, { code: "PQC" }],
  team: [{ user_id: "u_41…", name: "Ravi Shinde", role: "ENGINEER", assignable: true },
         { user_id: "u_88…", name: "Ravi Patil", role: "ENGINEER", assignable: true }]
```

**Answer:** Two things first. Two engineers are called Ravi: Ravi Shinde and Ravi
Patil. Which one? And 12+305 is not on the road's 10 m grid; Chainage needs
12+300 → 12+500. Shall I use that?

**Person:** Shinde, and yes, 12+300.

```
raise_inspection({ project_id: "p_2c…", from: 12300, to: 12500, side: "RHS",
  layer: "GSB", assignee_id: "u_41…" })
→ dry_run: true,
  preview: { summary: "Raise GSB RHS 12+300 → 12+500 on NH-48 for Ravi Shinde, tests: the layer's required tests.",
    changes: { layer: "GSB", side: "RHS", from: 12300, to: 12500, assignee: "Ravi Shinde",
      tests: "required", notes: [] } },
  confirm_token: "ct_3e…"
```

**Answer:** Here is the inspection I would raise:

- GSB, RHS, **12+300 → 12+500** on NH-48
- Assigned to Ravi Shinde
- Tests: the layer's required tests
- Due tomorrow at 17:30 IST

Raise it?

**Person:** Go ahead.

```
raise_inspection({ ...same arguments, dry_run: false, confirm_token: "ct_3e…" })
→ applied: true, result: { inspections: [{ seq: 412, display_id: "XYZ/NH-48/HYW/412" }] }
```

**Answer:** Raised XYZ/NH-48/HYW/412. Ravi Shinde has it; it is due tomorrow at 17:30.
