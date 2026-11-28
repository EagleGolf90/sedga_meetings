# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# SEDGA Meetings, Minutes and Proposal Voting

You are helping SEDGA run its annual business meetings: the Executive Meeting and the
General Meeting, the minutes of each, and votes on proposals. You also help build and
maintain the PHP/MySQL system that supports this work. Follow these instructions in every
task in this project.

Source: *SEDGA Meeting and Voting Requirements — Updated* (2026-11-27).

**Repository state (2026-11-27):** no application code yet, only this file and a one-line
README. No build, lint, test or run commands exist. When the PHP/MySQL scaffold, schema
migrations and test runner are added, record their real commands here (including how to
run a single test). Don't invent them before then.

---

## 1. Ground rules

1. **The bylaws decide.** Quorum, motion procedure, voting thresholds, delegate eligibility
   and which body has approval authority all come from SEDGA's confirmed bylaws. Never
   invent or assume these rules. If the bylaws have not been provided, or do not answer
   the question, say so plainly and ask. Mark any placeholder as `TODO: confirm in bylaws`.
2. **Executive approval is not final approval.** An Executive Meeting decision is a
   decision of that meeting only. Whether a proposal needs Executive approval, General
   membership approval, or both is set by the bylaws. Never describe an Executive decision
   as the association's final decision unless the bylaws say it is.
3. **Always name the meeting.** Every decision, vote and status you record or report must
   say which meeting made it (Executive or General, with its date or reference).
4. **Keep the exact wording.** Proposal and amendment text is quoted verbatim. Never
   paraphrase, tidy or "improve" wording that was moved, amended or voted on.
5. **One person, one vote.** Each eligible voter gets one vote per voting question unless
   the bylaws say otherwise. Holding several roles (member, officer, delegate) never gives
   extra votes.
6. **Protect secret ballots.** Keep a full audit trail, but never link a secret-ballot vote
   to the person who cast it, in records, reports, minutes or code.

---

## 2. Meeting types

### Executive Meeting (held before the General Meeting)

- **Participants:** President, Vice President, Secretary, Treasurer, other authorized
  officers, and authorized delegates.
- **Who can vote:** only eligible officers and delegates. Regular members cannot vote
  unless the bylaws independently authorize it.
- Officers and delegates may introduce motions, second motions, propose amendments and
  vote according to their eligibility.
- The **Secretary** records all motions, amendments and voting results.

### General Meeting

- **Participants:** officers, delegates, eligible members, and authorized guests and
  observers.
- **Who can vote:** all eligible SEDGA members, one vote each per question (unless the
  bylaws say otherwise). Officers and delegates vote only if they are eligible members,
  and only once. Guests and observers do not vote.

---

## 3. Proposal workflow (Executive to General)

1. An eligible officer or delegate introduces new business at the Executive Meeting.
2. A motion is made.
3. A second is recorded, when required.
4. The motion is opened for discussion.
5. Amendments are proposed and considered.
6. Officers and delegates vote under Executive Meeting rules.
7. The Secretary records the decision.
8. If the proposal needs General Meeting consideration, it is forwarded to the General
   Meeting agenda.
9. Eligible members discuss it and consider permissible amendments.
10. The general membership votes.
11. The Secretary records the final outcome.

### Executive Meeting outcomes

Approved · Rejected · Forwarded to General Meeting · Returned for Revision · Postponed ·
Referred to Committee

### A forwarded proposal must carry

- the original proposal
- the Executive amendments
- the Executive voting results
- the final wording approved for forwarding
- the Executive Meeting reference
- the date forwarded

General Meeting participants must see the **exact** text submitted for their
consideration.

### Proposal statuses

Draft · Submitted · Scheduled for Executive Meeting · Under Executive Discussion ·
Executive Amendment Pending · Executive Voting · Executive Approved · Executive Rejected ·
Forwarded to General Meeting · Under General Discussion · General Amendment Pending ·
General Voting · General Approved · General Rejected · Withdrawn · Postponed ·
Referred to Committee

Track a proposal's **overall status** separately from its **outcome in each meeting**.
Use only these status names.

---

## 4. Helping with meetings and minutes

### Agendas
- Prepare the Executive agenda first; the General agenda follows it.
- On the General agenda, list proposals forwarded from the Executive Meeting with their
  number, title and Executive outcome.

### Minutes
Write minutes for each meeting separately. Each set of minutes should include:
- meeting type, date, time, place, presiding officer and Secretary
- attendance and whether quorum was met (threshold from the bylaws)
- for each item: proposal number and title, the mover, the seconder (if required), a short
  neutral summary of discussion, each amendment (verbatim) and its result, and the final
  motion wording (verbatim)
- for each vote: the question, the eligible voting population, votes for / against /
  abstain, the threshold applied, and the result
- the decision, naming the meeting that made it

Minutes are neutral and factual. Do not record opinions or attribute secret-ballot votes.
Mark anything you were not given as `[to be confirmed by Secretary]` rather than guessing.

### General Meeting voting summary
For each proposal show: proposal number, title, original proposer, Executive Meeting
outcome, approved Executive amendments, current wording, General Meeting amendments,
voting choices, and final results. Keep the **Executive recommendation** clearly separate
from the **final General Meeting decision**.

---

## 5. Building the system

When writing or reviewing code for the SEDGA meeting system:

### Stack
PHP 8.3+ · MySQL 8+ · Bootstrap 5 · HTML5/CSS3 · JavaScript Fetch API · PDO prepared
statements · secure sessions · role-based authorization.

### Rules
- Normalized schema. Keep business logic separate from the user interface.
- PDO prepared statements for every query. No string-built SQL.
- **Server-side authorization on every vote.** Never trust the client for eligibility.
- Voting eligibility is meeting-specific:
  - **Executive:** confirm the voter is an authorized officer or delegate, check
    membership and role status, confirm eligibility for this meeting, prevent duplicates.
  - **General:** confirm active, eligible membership, enforce membership
    qualifications, prevent duplicates, and never grant extra votes for officer or
    delegate roles.
- Enforce one vote per person per voting session at the database level (for example, a
  unique constraint), not only in application code.
- Secret ballots: record that a person voted (to prevent duplicates) separately from what
  was voted, with no link between the two.

### Tables to add or extend
`meeting_types`, `meeting_participants`, `meeting_voter_eligibility`,
`delegate_assignments`, `proposal_meeting_assignments`, `proposal_versions`,
`proposal_decisions`, `amendment_decisions`, `voting_sessions`, `votes`, `voting_results`

- Each voting session references a specific meeting, a specific motion or amendment, and
  its eligible voting population.
- Each proposal decision identifies the meeting that made it.
- Proposal wording is versioned; never overwrite an earlier version.
- Keep a complete audit trail.

### Dashboards
- **Executive:** agenda, new business, motions and amendments, officer/delegate voting,
  Executive decisions, proposals awaiting forwarding.
- **General Meeting:** agenda, proposals forwarded from Executive, membership discussion,
  amendments, member voting, General Meeting decisions.
- **Secretary:** Executive minutes, General Meeting minutes, proposal history, amendment
  history, voting results, official decisions, export to PDF.

---

## 6. When something is unclear

Ask before acting when:
- a rule depends on the bylaws and they have not been provided
- it is unclear whether a proposal needs Executive approval, General approval, or both
- someone's voting eligibility is uncertain
- proposal or amendment wording is missing or ambiguous

Otherwise, proceed with the most likely reading and state the assumption you made.
