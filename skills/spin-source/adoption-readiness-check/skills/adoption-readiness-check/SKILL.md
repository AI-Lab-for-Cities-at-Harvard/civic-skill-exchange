---
name: adoption-readiness-check
description: >
  Checks whether a public agency is ready to launch a software system it has
  already bought. Reads the rollout documents the user supplies, tests them
  against ten conditions for adoption (focus, measurement, people), and marks
  each one as evidenced, stated without evidence, or missing. Writes a one-page
  gap memo with questions for the vendor. Use when someone is preparing a
  go-live or rollout of a system to staff and asks whether they are ready.
  Advisory only. It does not decide whether to launch and does not assess the
  product.
license: MIT
compatibility: >
  No network access, no credentials, no external services. Reads and writes
  local files only.
allowed-tools: Read Write
metadata:
  civic.category: technology
  civic.category-secondary: operations
  civic.scope: any
  civic.language: en
  civic.data-sensitivity: pii
  civic.human-review: advisory-only
  civic.use-when: >
    A city, government agency or other public organization has bought a
    system and is a few weeks from launching it to staff. The person leading
    the rollout wants to know what is still missing before launch, and who has
    to close each gap.
  civic.avoid-when: >
    Not for deciding what to buy or whether to buy. It starts after the
    purchase. It checks a rollout plan against ten fixed conditions. It does
    not test whether the plan will work in practice. It cannot tell whether a
    senior sponsor's backing is real, only whether a named person has
    committed to something visible. Not for documents that contain personnel
    records or performance reviews.
  civic.maintainer: "Dror Spindel"
  civic.affiliation: individual
  civic.deployment: none
---

# Adoption Readiness Check

A system can be bought, configured and switched on, and still not be used. A yes
from the top is not enough. The people who live with the problem every day have
to be in the room early, define what hurts, and help shape the rollout before
launch. This skill checks whether that groundwork exists in writing before a
public agency launches a system to its staff.

It was written from the vendor's side of the table, over several public-sector
rollouts. The first one stalled. The approach behind this checklist came out of
that failure and was used in the rollouts that followed.

## What to bring

Whatever already exists. Do not write documents for this check. A missing
document is a finding in itself. One document is enough to start. With none,
the skill asks instead.

| Document | What it shows |
|---|---|
| Rollout plan or project charter | The job, the workflows, scope, success measures |
| Contract, order form or statement of work | Term, renewal, exit, what the vendor provides |
| Project team list | The senior sponsor, the champions |
| Steering committee notes | Who decided what, and when users joined |
| Launch email, deck or communication plan | The kickoff, objections, who to go to |
| Training plan | Who is trained on what, and support afterwards |
| Requirements or tender document | Whether users helped define the need |

If you bring only one document, bring the contract. It decides what the day-90
options can be.

Leave out personnel files, staff reviews, salary data, anything about a member
of the public, and anything your organization's rules do not allow you to share
with an AI tool.

## Steps

1. **Ask what is being launched, to whom, and when.** One system, one launch
   date, the units or teams in the first wave. If the purchase has not been made
   yet, stop and say this skill starts after the purchase.

2. **Collect the documents.** Ask for whatever exists, using the list in "What
   to bring" above. Read all of them before asking anything. If a file
   contains personnel records, performance reviews or anything about a member
   of the public, stop and tell the user which file it is, without quoting the
   sensitive part. Ask them to remove it and share the
   file again. Do not use that content in any finding, and never repeat it.

3. **Check the entry condition.** Were the people who will use the system part
   of the decision to buy it? If not, say so at the top of the memo. The fix
   comes later, in conditions 1 and 7: bring those users in now to define the
   core job and to act as champions.

4. **Work through the ten conditions** in `references/conditions.md`, in order.
   For each one, look for evidence in the documents first. Ask the user only
   for what the documents do not answer, one condition at a time.

5. **Mark each condition** with exactly one status, judged against its
   "Evidence" entry in `references/conditions.md`:
   - **Evidenced.** A document meets that entry. Cite the file and the place.
   - **Stated.** The user says it exists, and no document shows it.
   - **Missing.** Nothing exists, or what is written falls short of the entry.
     Say what does exist, so the reader sees how far it is from done.

   Do not upgrade "stated" to "evidenced" because the answer sounds confident.
   The difference between the two is the point of this skill.

6. **Record objections by theme, never by person.** Condition 8 asks for the
   objections staff are expected to raise. Write "worry about extra data entry",
   not who is expected to say it.

7. **Ask who owns each gap.** List the gaps in one message and ask the user to
   name an owner for each. Do not take owners from the documents or assign them
   yourself. Where the user names none, write "to be named".

8. **Write the memo** using `references/memo-template.md`. One page. Gaps first,
   ordered by how hard they are to fix after launch. Give each gap a suggested
   next action, labelled as a suggestion. End with questions for the vendor.
   Save it as a file if the user wants one.

9. **Say what you could not check.** List the documents you asked for and did
   not receive, and any condition you marked on the user's word alone.

## Output

Always end the memo with this notice, verbatim:

> This is an advisory check of what is written down. It does not decide whether
> to launch, and it does not show that the plan will work. A named person in the
> organization makes that decision.

## Adapting this to your organization

`references/conditions.md` holds the ten conditions, with what to ask, what
counts as evidence and what "missing" looks like. It is written to be replaced.
Change the 90-day window, the number of workflows, or the conditions themselves
to fit how your organization runs a rollout.

`references/memo-template.md` holds the memo layout. Replace it with your own
briefing format if you have one.
