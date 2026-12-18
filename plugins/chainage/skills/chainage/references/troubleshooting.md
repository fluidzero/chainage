# Troubleshooting

A request the server refuses before any tool runs comes back as a JSON-RPC error
with HTTP 401, 403 or 429 and the code in `error.data.code`. A tool that refuses
answers `isError` with `{ error: { code, message, retryable } }`. The message is
written for people: repeat it, then say what happens next. Never retry a write by
inventing a new argument; never retry anything more than once without a reason.

## Access and identity

**401 `UNAUTHENTICATED`.** No sign-in, or it expired. Ask the person to reconnect
Chainage in their client. Stop until they have.

**403 `FORBIDDEN`.** The signed-in account has no active Chainage access (no user,
or a disabled one). They sign in with their Chainage account or ask their
administrator for an invitation.

**403 `AGENT_ACCESS_OFF`.** The organization has turned agents off. An administrator
changes it on Chainage's AI assistants page. Nothing else works until then.

**403 `CONNECTION_REVOKED`.** The person revoked this app on the AI assistants page. It stays
refused for them; they remove and reconnect it from the client. Do not retry.

**`FORBIDDEN_ROLE`.** The person's role may not do this. Name the role that can (see
[permissions.md](permissions.md)) and, if useful, who on the team holds it
(`get_project`). Do not look for another tool that does the same thing.

**`AGENT_ACCESS_READ_ONLY`.** Agents may read but not change records here. Offer the
read-only answer; the person makes the change in the app, or an administrator
allows writes.

**`NOT_AVAILABLE`.** The tool is switched off on this server (reporting). Say so and
use what is listed.

## The write protocol

**`STALE`.** Someone changed the record between your dry run and the confirm (new
evidence, a decision, a reassignment). Read it again (`get_inspection`), redo the
dry run, show the person the new preview including what changed, and ask again.

**`CONFIRM_TOKEN_INVALID`.** The token expired (10 minutes) or was minted for other
arguments, another tool or another person. Redo the dry run with the arguments the person approved, show
the preview, ask again.

**`IDEMPOTENCY_IN_FLIGHT`.** The same confirm is still running. Wait a few seconds,
then read the record to see whether it applied.

**`IDEMPOTENCY_INTERRUPTED`.** A previous confirm never finished; it may or may not
have applied. Read the record first. If the change is not there, redo the dry run.

## Rate limits

**429 `RATE_LIMITED`.** Past 120 calls a minute for the person or 600 for the
organization. Wait `retryAfterSeconds` (also the `Retry-After` header), then retry once.
If you are fetching many records, switch to a summary list or narrower filters
instead of single reads.

## Validation (`VALIDATION`)

Read the message; it names the field.

| Message is about | Fix |
|---|---|
| Chainage not on the grid | Propose the stretch widened outward to `road.cell_size` and wait for the person's agreement; the server never snaps it |
| Chainage outside the road | Check the extent in `get_project`; ask the person which stretch they meant |
| Start not before end | Swap only if the person clearly gave the range reversed; say so |
| Unknown test code | `list_tests` and copy the code exactly, punctuation included |
| Unknown or unassignable assignee | `get_project` team; pick someone `assignable`, or ask |
| Work sequence (layer below not approved) | Repeat the uncovered metres; offer `get_road_status` for the layer below. Do not change the layer or stretch to get around it |
| Remarks missing (reject) | Ask the person what is wrong and where |
| Remarks not a reason (approve over a FAIL) | Ask the person why they accept the failed result |
| Values for a manual test | `list_tests` for the `inputs` keys; use the person's numbers |
| A cursor | Cursors belong to the tool (and `list_my_work` lane) that returned them; start again without one |

## Conflicts (`CONFLICT` and the route's own codes)

The record's state does not allow the action; the code and sentence are the
route's. Common cases:

| Case | Explain |
|---|---|
| Already decided | A decided inspection does not change; a re-test is a new inspection |
| Submitted, the assignee tries to decide | An approver decides it now |
| Approver on an inspection still with its assignee | It is waiting for evidence; decide after it submits |
| Evidence under review | A sheet is still being read or reviewed in the app; approving waits for it, rejecting does not |
| Cancel with evidence | It has evidence, so it cannot be cancelled; reject it or reassign it instead, as the person decides |
| Result already completed | A completed result is not overwritten; corrections to sheets happen in the app |
| Inspection not open | Nothing can be recorded on a submitted or decided inspection |

## Not found (`NOT_FOUND`)

The id is wrong, cancelled, or belongs to another organization (which reads as not
found). Search again with what the person said; never guess a nearby number.

## Things that look wrong but are not

- **The inspection did not submit after the last result.** A sheet is still being
  read or reviewed, or a required test still lacks evidence. `get_inspection`'s
  evidence sentence says which.
- **An approved stretch shows in progress.** A newer inspection was raised over it
  (a re-inspection). The newest covering inspection controls the status.
- **A rejected stretch shows approved.** A newer re-test over it was approved.
- **Approved metres went down.** A newer open or rejected inspection now controls
  ground that was approved (`advance_30d_m` can be negative).
- **A result is RECORDED, not PASS.** The test has no acceptance rule; the
  Authority's Engineer judges it.
- **The list is shorter than expected.** Cancelled inspections never appear, and the
  page may not be the last: check `cursor`.

## Server errors

**`INTERNAL` or no answer.** Retry a read once. Do not retry a confirm blindly:
read the record first to see whether it applied (a confirm repeated with the same
token returns the first outcome). If it persists, tell the person and give the time
of the call.
