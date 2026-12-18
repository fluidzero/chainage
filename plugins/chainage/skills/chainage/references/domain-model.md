# Chainage domain model

Use these words and rules when you explain anything. The server computes every
status below; read it from the tools and repeat it, do not re-derive it.

## The road

- **Chainage** is distance along the alignment in metres. Written `km+mmm`:
  `130+520` is 130,520 m. A stretch is `[start, end)`: `12+300 → 12+500` covers
  12,300 up to but not including 12,500.
- The road has an **extent** (first and last chainage) and a **cell size** (often
  10 m). Inspections start and end on cell boundaries.
- **Side**: `LHS` or `RHS`, each carriageway side tracked separately.
- **Layers** are the pavement courses, bottom to top. Common codes: `EW`
  (earthwork), `GSB` (granular sub-base), `DLC` (dry lean concrete), `PQC`
  (pavement quality concrete). Each project defines its own set; read it from
  `get_project`.
- **Components** are agreement-defined features that do not cover the road:
  structures (for example box culverts, minor bridges, pipe culverts), drains (in
  runs, which may stop and resume) and junctions. Each has **stages** that are
  inspected and approved one by one, and raised only in the Chainage app. Their
  status reads Not started, In progress, Approved or Rejected
  (`get_road_status` `components`).

## Inspections (RFIs)

An RFI here is a **request for inspection**, not a request for information. Each
has a display id with the project's prefix and a number (`ABC/SH-30/HYW/357`;
tools use `seq: 357`), a stretch, a side and a layer (or a component and stage),
tests, a raiser, an assignee and a deadline.

**Status** moves one way:

```
RAISED → IN_TESTING → SUBMITTED → APPROVED
                                 → REJECTED
```

- RAISED: waiting for the assignee to test.
- IN_TESTING: some evidence is in.
- SUBMITTED: every due test has evidence; waiting for an approver.
- APPROVED: signed off. REJECTED: must be re-tested.
- IN_TESTING and SUBMITTED are reached only through evidence, never set by hand.
- A RAISED inspection with no evidence can be cancelled; it then leaves every list.
  A decided inspection cannot be cancelled.

**Deadline**: the day after it was raised, at 17:30 on the project's clock (its
time zone; India by default). **Overdue** means still RAISED or IN_TESTING, not yet
inspected, past the deadline.

## Tests and evidence

- Each test has a **code** (verbatim from the standard, such as
  `IS: 2720, Part 28`), a **name** (such as `Field Compaction (FDD)`), and an
  **acceptance** rule written as the specification states it (`> 98%`,
  `LL < 25% & PI < 6%`, `< 2%`), or none.
- **Required** tests gate submission. **As-required** tests do not gate, unless the
  inspection has no required test at all, in which case every test on it gates.
- **Entry modes**: `manual` (values keyed in, judged against the rule),
  `record_only` (recorded without values), `sheet` (a field density sheet uploaded,
  read and reviewed by an engineer), `docs_only` (completes on its documents).
  Sheets and documents are handled in the Chainage app; `record_test_result` takes
  `manual` and `record_only` tests.
- **Result states**: PENDING_MANUAL (placeholder, not evidence), PENDING and
  PROCESSING (a sheet being read), NEEDS_REVIEW (a sheet waiting for an engineer to
  confirm), PASS, FAIL, RECORDED.
- **Evidence** is PASS, FAIL or RECORDED. **FAIL is evidence**: a failed test is a
  completed test, and submitting it is how a rejection usually happens.
- A test with no acceptance rule can only be RECORDED (captured and stored, for the
  Authority's Engineer to judge), never PASS or FAIL.
- Tests can be added to an open inspection, never removed if required or holding
  evidence. Evidence is never deleted. A completed result is not overwritten.
- An inspection keeps the test rules it was raised under, even if the catalogue
  changes later.

## The evidence gate and auto-submit

The moment the last due test has evidence, the inspection submits itself to an
approver; nobody has to press anything. It does not submit while a sheet on it is
still being read or awaits review. `get_inspection` returns the computed sentence
saying what it waits on; `submit_inspection` returns the same reason if it cannot
submit. Repeat that sentence.

## Decisions

- An approver or admin decides a SUBMITTED inspection.
- The assignee may close their own inspection while it is RAISED or IN_TESTING:
  they may always reject it, but approve it only if they are an approver or admin.
- Nobody approves while a result is still being read or reviewed.
- Rejecting needs remarks. Approving over a FAIL needs remarks that give the reason
  ("ok", "approved", "done" are refused). Full rule: [permissions.md](permissions.md).

## Road status and re-tests

- Status on the road is **derived** from inspections, never stored. For each point
  on a layer and side, the **controlling** inspection is the most recently raised
  one covering it. `get_road_status` names the result in four words:
  - **Not assigned**: no inspection has been raised there;
  - **Rejected**: the controlling inspection was rejected and needs a re-test;
  - **Approved**: the controlling inspection is approved;
  - **Awaiting approval**: it is raised, in testing or submitted.
- **Re-inspection** is always allowed, over any ground, at any time. A new
  inspection over a rejected stretch is the **re-test**; once it is approved the
  stretch shows approved. Raising over approved ground turns it back to awaiting
  approval until decided. Every earlier record stays.
- **Needs attention** (derived): overdue; rejected with no newer inspection covering
  that stretch on the same layer and side; a FAIL with no such re-test.

## Work sequence

A project may require a lower layer to be approved before the one above it can be
raised on the same stretch and side, and may tie layers to component stages. When
enforced, a raise over ground that is not ready is refused with the metres that are
uncovered. That is the rule working, not an error to route around.

## Progress

`get_progress` gives, per layer and side:

- **Approved metres** (`approved_m`), from the controlling inspections.
- **30-day advance** (`advance_30d_m`): approved metres now minus 30 days ago;
  negative when re-tests re-opened approved ground faster than new ground was
  approved.
- **Ready for the layer above** (`ready_for_next_m`): approved metres the layer above
  has not raised at all (null for the top layer), and **days of cover**
  (`days_of_cover`): that ground at the layer above's recent daily pace.

The Chainage app's Progress screen also draws each layer's **front** (where its
longest continuously approved stretch ends; work often starts mid-road). The tools
do not return a front, a percentage or what holds it: do not compute them. Describe
runs from `get_road_status` (`detail: "full"`) instead, and point to the app for the front.

## Roles

QS raises inspections. ENGINEER records evidence. APPROVER decides. ADMIN may do all
three. Detail in [permissions.md](permissions.md).
