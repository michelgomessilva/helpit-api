# PRD — HelpDesk Hub API

> **PRD (Product Requirements Document)** — the business layer that sits **above** the features.
> It describes **WHAT** the product does and **WHY**, with **no implementation detail**
> (no classes, endpoints, migrations, or code plans). One **living** PRD per product;
> it evolves over time. The PRD feeds the **PROJECT** (technical breakdown into sprints),
> which feeds the `F00XX` features of the RDPI workflow.
>
> Hierarchy: **PRD → PROJECT → Sprint → Feature F00XX → Slice F00XX.N → RDPI**.

---

## Metadata

| Field            | Value                                  |
| ---------------- | -------------------------------------- |
| Product          | HelpDesk Hub API                       |
| Status           | active                                 |
| Owner            | Michel Silva (Product / Tech Lead)     |
| Last updated     | 2026-06-21                             |
| Source of truth  | This document (business). For engineering context see `docs/spec-driven-development.md`. |

---

## §1 — Problem

> The pain or opportunity the product addresses. Context and evidence — not a solution.

- **Problem statement:** Companies of any size constantly field internal support requests — broken computers, system-access requests, equipment orders, printer errors, corporate e-mail support — but most handle them through scattered channels (e-mail, chat, hallway conversations). Requests get lost, no one owns them, there is no status, no priority, no history, and no way to tell whether support is keeping up.
- **Who has it:** **Employees** who need a problem solved; **support agents** who must triage and resolve work without a single queue; **team managers** who have no visibility into volume, backlog, or response times; **administrators** who must keep the catalog of request types and access rules consistent.
- **Why now / evidence:** Internal-support volume is invisible until it becomes a complaint. Without a system of record there is no SLA, no audit trail, and no metrics — so staffing, prioritization, and process decisions are made blind. A lightweight, structured ticketing platform turns informal requests into a measurable, accountable workflow.
- **Cost of inaction:** Requests stall and recur; agents firefight instead of prioritizing; managers cannot justify headcount or spot bottlenecks; there is no defensible record of who did what and when. Support quality silently degrades as the company grows.

---

## §2 — Goals

> Measurable business/product goals. Be explicit about **non-goals** to bound ambition.

**Goals (measurable):**

- **G1 — Single system of record for internal support.** ≥ 90% of internal support requests are opened as tickets (vs. ad-hoc channels) within the first quarter of adoption per organization.
- **G2 — Faster, accountable response.** Establish and meet SLA targets by priority, with **median first-response time ≤ the SLA for each priority tier** for ≥ 80% of tickets.
- **G3 — Resolution within SLA.** ≥ 85% of tickets are resolved within their priority-based SLA window.
- **G4 — Quality of resolution.** Ticket **reopen rate ≤ 10%** — closures hold, because tickets cannot be closed without a recorded resolution.
- **G5 — Management visibility.** Managers can see live queue volume, backlog, and SLA compliance for their team without exporting data or asking agents.
- **G6 — Strict tenant isolation.** **Zero** cross-tenant data access incidents: an organization never sees another organization's tickets, users, categories, or metrics. (Security invariant, measured as an absolute.)

**Non-goals (explicitly not pursued by this PRD):**

- Not a **customer-facing / external** support desk (B2C help center, public knowledge base). Scope is **internal** support within an organization.
- Not a **live-chat / real-time messaging** product — communication is asynchronous via tickets and comments.
- Not an **ITSM suite** (change management, CMDB, asset inventory, procurement workflows). It is focused ticketing, not full ITIL.
- Not a **front-end product** — this is an API. UI/UX of any consuming client is out of this PRD's responsibility.

---

## §3 — Out of Scope

> What we will **not** build (now), to prevent scope creep. Different from non-goals:
> these are concrete capabilities deliberately deferred or excluded.

- **File attachments / binary storage.** Tickets and comments are text-first for the initial PROJECTs; only attachment *metadata* is modeled, with actual upload/storage deferred.
- **Real-time delivery.** No WebSockets/push; notifications (when they arrive via EP07) are asynchronous and fire-and-forget.
- **Public self-service knowledge base / FAQ.**
- **Billing, licensing, or per-seat monetization** of tenants.
- **Cross-tenant analytics or global admin console** — each organization is isolated; there is no super-admin reporting across tenants in this iteration.
- **The live execution of EP07 (External Integrations) and EP08 (AI & Automation)** — these are documented as later-phase epics for roadmap visibility (see §4/§5) but are **not in scope for the first PROJECT**; they are activated only when promoted to a concrete initiative via `/new-project`.

---

## §4 — Epics

> Large blocks of product capability. Each epic has a short id (`EP01`, `EP02`…),
> a title, and a one-sentence description. Epics are the unit a **PROJECT** breaks into sprints.

| Epic   | Title                          | One-sentence description                                                                 |
| ------ | ------------------------------ | ---------------------------------------------------------------------------------------- |
| EP01   | Ticket Lifecycle & Workflow    | Create, view and update internal tickets through a valid status flow with enforced workflow rules. |
| EP02   | Ticket Categorization          | Organize tickets under an admin-managed catalog of categories so requests are routed and reported by type. |
| EP03   | Comments, History & Audit      | Capture the conversation and a tamper-evident timeline of every change on a ticket.        |
| EP04   | Identity, Roles & Access (RBAC)| Authenticate users and enforce role- and tenant-scoped access so each persona sees only what it should. |
| EP05   | SLA & Prioritization           | Assign priorities and measure tickets against priority-based SLA targets.                  |
| EP06   | Search, Filtering & Reporting  | Find tickets via filters, ordering and pagination, and surface team metrics for managers.  |
| EP07   | External Integrations          | _(Later-phase)_ Notify and exchange ticket events with external systems (e-mail, chat webhooks, SLA calendars). |
| EP08   | AI & Automation                | _(Later-phase)_ Assist triage with automated suggestions (category, priority, summaries, duplicate detection). |

> **Cross-cutting invariant — Multi-tenancy.** Every tenant-scoped entity carries a `tenant_id`; the tenant is resolved from the request context (never the body), and every read/write is filtered by it. This is a security invariant woven through **all** epics (especially EP04), not a standalone deliverable — see §2 G6 and §6.

---

## §5 — User Stories

> Per epic: **"As [persona], I want [action], so that [value]."**
> Acceptance is described in **value** terms here, not technical terms (technical
> criteria live in the PROJECT / feature specs).
> Personas: **Employee** (requester), **Agent** (support), **Manager** (team lead), **Admin** (platform/catalog owner).

### EP01 — Ticket Lifecycle & Workflow

- **US01.1** — As an **employee**, I want to open a ticket describing my problem, so that my request is recorded and someone becomes accountable for it.
  - Value criteria: every submitted request results in a tracked ticket with an owner-visible status; nothing is lost in a chat or inbox.
- **US01.2** — As an **agent**, I want to move a ticket through its statuses (e.g. open → in progress → resolved → closed), so that everyone knows the real state of the work.
  - Value criteria: status always reflects reality and only valid transitions are allowed; no ticket jumps to an impossible state.
- **US01.3** — As an **agent**, I want to be prevented from closing a ticket without recording a resolution, so that closures are trustworthy and reopen rates stay low.
  - Value criteria: a closed ticket always carries a resolution; closures without one are rejected. (Supports G4.)
- **US01.4** — As an **employee**, I want to follow the status of my own ticket, so that I know whether and when it will be handled.
  - Value criteria: the requester can always see current status without asking an agent.

### EP02 — Ticket Categorization

- **US02.1** — As an **employee**, I want to choose the category that fits my request (e.g. hardware, access, e-mail), so that it reaches the right support track faster.
  - Value criteria: every ticket carries a meaningful category; mis-routing drops.
- **US02.2** — As an **admin**, I want to manage the catalog of categories, so that the list stays relevant as the organization's needs change.
  - Value criteria: categories can be curated by an admin without engineering involvement; obsolete options don't clutter requesters' choices.

### EP03 — Comments, History & Audit

- **US03.1** — As an **employee or agent**, I want to add comments to a ticket, so that context and updates live with the request instead of in side channels.
  - Value criteria: the full conversation is readable on the ticket itself.
- **US03.2** — As an **agent**, I want comments blocked on tickets that are already closed, so that activity on resolved work is handled through a deliberate reopen, not silent edits.
  - Value criteria: closed tickets reject ordinary comments; the audit trail stays coherent.
- **US03.3** — As a **manager or admin**, I want a history of every status change and key action on a ticket, so that there is an audit trail of who did what and when.
  - Value criteria: any change can be traced to an actor and a time; the timeline cannot be silently rewritten.

### EP04 — Identity, Roles & Access (RBAC)

- **US04.1** — As a **user**, I want to register and log in, so that my actions are tied to my identity and my data is protected.
  - Value criteria: only authenticated users act; actions are attributable.
- **US04.2** — As an **employee**, I want to see only my own tickets, so that my requests stay private to me and those handling them.
  - Value criteria: an employee never sees another employee's tickets.
- **US04.3** — As an **agent**, I want to see and work the tickets assigned to me, so that I can focus on my queue.
  - Value criteria: agents see their assigned/relevant tickets, not the entire organization's private requests.
- **US04.4** — As an **agent**, I want assignment of a responsible agent to be restricted to authorized roles, so that ownership is controlled rather than arbitrary.
  - Value criteria: only permitted roles can (re)assign a ticket's owner.
- **US04.5** — As a **manager**, I want to see metrics for my team, and as an **admin** I want to manage categories and permissions, so that each role has exactly the reach its job requires.
  - Value criteria: each role's visibility and powers match its responsibilities — no more, no less.
- **US04.6** — As an **organization**, I want my data fully isolated from every other organization, so that tenancy is a hard security boundary.
  - Value criteria: no request, by any role, ever returns another tenant's data. (Supports G6.)

### EP05 — SLA & Prioritization

- **US05.1** — As an **employee or agent**, I want each ticket to carry a priority, so that urgent problems are handled before routine ones.
  - Value criteria: tickets are workable in priority order; urgency is explicit.
- **US05.2** — As the **organization**, I want high priority to require a justification, so that "urgent" stays meaningful and isn't abused.
  - Value criteria: a high-priority ticket without justification is rejected; priority inflation is curbed.
- **US05.3** — As a **manager**, I want SLA targets that differ by priority, so that expectations match the severity of the request.
  - Value criteria: each priority has its own response/resolution target, and tickets are measurable against it. (Supports G2/G3.)

### EP06 — Search, Filtering & Reporting

- **US06.1** — As an **agent**, I want to filter tickets by status and priority (and other attributes), so that I can find the work that matters now.
  - Value criteria: the relevant subset is retrievable quickly without scanning everything.
- **US06.2** — As any **user**, I want results paginated and ordered (by date, priority, status), so that large volumes stay navigable and fast.
  - Value criteria: lists remain responsive and predictable as ticket volume grows.
- **US06.3** — As a **manager**, I want metrics on my team's queue (volume, backlog, SLA compliance), so that I can manage capacity and spot bottlenecks.
  - Value criteria: managers get an at-a-glance read on team health without manual data wrangling. (Supports G5.)

### EP07 — External Integrations _(later-phase — roadmap only)_

- **US07.1** — As an **employee or agent**, I want to be notified (e.g. e-mail, chat webhook) when a ticket I care about changes, so that I don't have to poll for updates.
  - Value criteria: relevant parties learn of meaningful changes without checking manually.
- **US07.2** — As the **organization**, I want SLA calculations to respect working days/holidays and to emit events to external systems on status change, so that SLAs are fair and other tools stay in sync.
  - Value criteria: SLA clocks reflect real working time; downstream systems receive ticket events.

### EP08 — AI & Automation _(later-phase — roadmap only)_

- **US08.1** — As an **employee**, I want a suggested category and priority when I open a ticket, so that triage is faster and more consistent.
  - Value criteria: suggestions reduce mis-categorization and triage effort, while remaining overridable.
- **US08.2** — As an **agent**, I want long comment threads summarized and likely-duplicate tickets flagged, so that I spend less time reading and avoid redundant work.
  - Value criteria: agents reach context faster and duplicate effort drops.

---

## §6 — Technical Context (HIGH LEVEL only)

> **High level only.** Constraints, external integrations, macro non-functional
> requirements (scale, compliance), and architecture decisions already taken.
> **Do NOT** duplicate the detailed engineering context of `docs/spec-driven-development.md`,
> and do **not** add classes, endpoints, migrations, or an implementation plan here.

- **Constraints:**
  - Delivered as a **backend API** (no front-end in scope); consumed over HTTP by any client.
  - Built as an **evolutionary** product: it must start minimal (in-memory) and grow into a persistent, authenticated, observable service **without breaking its architecture**.
  - Developed under a **Spec-Driven Development (RDPI)** workflow with strict Clean Architecture / CQRS layering (see `docs/spec-driven-development.md` and `CLAUDE.md`).
- **External integrations** (later-phase, EP07 — not active now): transactional **e-mail** notifications; **chat webhooks** (Slack / Discord / Teams); a **holiday/working-calendar** source for SLA computation; and outbound **webhooks** to external systems on ticket-status change.
- **Macro non-functional requirements:**
  - **Multi-tenant from day one** — tenant isolation is a hard security boundary, measured as zero cross-tenant access (G6).
  - **Auditability** — status changes and key actions are traceable to an actor and time (EP03).
  - **Performance at volume** — listing/searching must stay responsive via filtering, ordering and pagination as ticket counts grow.
  - **Observability & reliability** — structured logging of creation/status changes and health/readiness signals are expected as the product matures.
  - **Security** — authenticated access with role-based authorization; least-privilege per persona.
- **Architecture decisions already made** (bound the solution space; kept macro):
  - **Multi-tenancy** is non-negotiable: `tenant_id` on every tenant-scoped entity, resolved from request context, enforced on every read/write.
  - **Unit of Work** owns the transaction boundary — one transaction per use case (commit on success, rollback on failure); no per-repository commits.
  - **Clean Architecture + CQRS** with a vertical-slice feature structure; routes delegate, handlers decide, repositories are abstractions.
  - **Evolution path is intentional**: in-memory persistence first, then a relational database — chosen so the domain stays storage-agnostic.

---

> Next step: turn an epic into a concrete initiative with **`/new-project`** (PROJECT layer → sprints).
