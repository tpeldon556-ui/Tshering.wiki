# Feature Spec · `<Feature Name>` · v<0.1>

> **Template** · Feature-level, sprint-sized. Target length: 2–5 pages. A mid-level engineer should be able to read this end-to-end in under 20 minutes and start coding.
> **How to use:** fill in every section. If a section genuinely doesn't apply, write "N/A — <reason>" rather than deleting it.

---

## § 01 · Login

| Field | Value |
|---|---|
| **Title** | `<log in>` |
| **Status** | Draft |
| **Version** | `0.1` |
| **Author(s)** | `<Tshering Peldon>` |
| **Reviewers** | Dev lead · QA lead · Design lead · Stakeholder |
| **Last updated** | `YYYY-MM-DD` |
| **Ticket / epic** | `<JIRA-123 / LIN-456>` |

## § 02 · TL;DR

Building a centralized digital catalog for office supplies that replaces manual email requests. It features Microsoft SSO authentication, role-based dashboards (Employee vs. Admin), and real-time inventory tracking. Ships v1 for internal testing by the end of April.

## § 03 · Problem Statement

One tight paragraph. Whose pain · how big · evidence · why now.

- **User segment:** `<All office employees and administrative staff>`
- **Pain:** `<Administrative overload and frequent stock-outs caused by manual, fragmented email tracking.>`
- **Scale:** `<50 requests/week across 7 departments with 0% real-time inventory visibility.>`
- **Evidence:** `<Documented "Manual Email Burden" 
- **Why now:** `<Need for a centralized audit trail to prevent resource waste and scaling bottlenecks.>`


## § 04 · Goals & Non-goals

### Goals (measurable)
- `<Easy login ·credentials handled via Microsoft SSO · 100%>`
- `<Reduced stockout · inventory accuracy rate increased · 95%>`
- `<Efficiency improvement · Average request processing time · 5 minutes (from current ~4 hours via email)>`

### Non-goals (explicit)
- Not: `<External vendor procurement or automatic purchasing from suppliers>`
- Not: `<Budgeting or cost-center charging (V1 is volume-tracking only)>`
- Not: `<Physical delivery service (self-pickup only)>`

## § 05 · Users & Personas

Name **2–4 concrete personas**. Real details — location, age, context, constraints.

### Primary — `<Kuenlay (Employee)>`
- `<context · 20 · Thimphu · Frequent user>`
- `<Wants to quickly grab a notepad; frustrated by waiting for email replies.>`

### Secondary — `<Rabden (Admin)>`
- `<context . 21 . Thimphu . High authority role >`
- `<Needs to see company's inventory levels; wants to approve requests with one click; hates manual data entry.>`

### Edge — `<Low-Bandwidth User>`
- `<context . Field staff on 3G network>`
- `<Needs the app to remain functional and login within 5 seconds despite slow connectivity >`

## § 06 · Functional Requirements

Numbered list. Each is one user-visible behaviour. Format: "As a X, I want Y, so that Z".

- **FR-01** · `<Microsoft SSO Login>` — As a user, I want to log in using my Microsoft account, so that I don't have to manage another password and it is more secure.
- **FR-02** · `<Visual Catalog>` - As an employee, I want to see items with emojis (e.g., 📝, 🖊️), so that I can quickly identify supplies. 
- **FR-03** · `<Stock Management>` - As an admin, I want to add or edit inventory, so that the catalog remains accurate.
- **FR-04** . `<Auto logout>` - As a security conscious user, I want the  system to log me out after 15 minutes of inactivity, so that my account stays safe.

## § 07 · Acceptance Criteria

Every FR gets 1–3 AC in **Given / When / Then** form. At least one edge case per FR.

### AC-01 · `<Microsoft Authentication>`
- **Given** I am on the login page.
- **When** I click "Login with Microsoft" and enter valid credentials.
- **Then** I am redirected to my specific dashboard in either employee or administration.

### AC-02 · `<Role Restriction>`
- **Given** I am logged in as an "Employee".
- **When** I try to manually access the /admin URL.
- **Then** The system denies access and redirects me to the order page.

### AC-03 · `<Error Messaging>`.
- **Given** A database connection failure.
- **When** I click the "Submit" button.
- **Then** The screen displays "Try again / Contact support" and does not create a duplicate entry.

## § 08 · Non-Functional Requirements

Only NFRs that apply to **this feature**. Use numbers, not adjectives.

| Category | Requirement |
|---|---|
| **Performance** | p95 response time for page loads; Login < 2s (5G) / < 5s (3G). |
| **Security** | Microsoft SSO; No cross-role account leakage. |
| **Reliability** | "Submit" button disabled on first click to prevent administrative spam. |
| **Accessibility** | All primary actions (Submit/Approve) on the Right Side (Thumb-zone). |
| **Scalability** | 30 concurrent users without degradation |
| **Compatibility** | iOS · Android . Windows |
| **Session** | Absolute session timeout after 15 minutes of idle time |


## § 09 · UX & UI

- **Entry point:** Microsoft SSO Portal.
- **Primary screen:** Dashboard (Grid of Item Cards for Employees / Table for Admins).
- **Secondary flows:** "My Request History" list.
- **States to cover:** Loading (Spinner), Error (Toast), Session Expired (Modal), Success (Green indicator).
- **Design file:** `<Figma link · frame name>`



## § 10 · Data Model

Sketch new or changed entities. Field name · type · constraints · relationships.

```
EntityName {
  id:          uuid (pk)
  microsoftId: string (unique, indexed)
  email:       string (unique)
  role:        enum ('Employee', 'Admin')
  lastLogin:   timestamp
  updatedAt:   timestamp
}

Item {
  id:          uuid (pk)
  name:        string (e.g., "📝 Notepad")
  emoji:       string (max 8)
  stockQty:    int (min 0)
  updatedBy:   fk → users.id
  updatedAt:   timestamp
}

Request {
  id:          uuid (pk)
  userId:      fk → users.id
  status:      enum ('Pending', 'Approved', 'Fulfilled', 'Rejected')
  totalItems:  int
  createdAt:   timestamp
  updatedAt:   timestamp
}

RequestItems {
  id:          uuid (pk)
  requestId:   fk → requests.id
  itemId:      fk → items.id
  quantity:    int (min 1)
}
```
- **Volume:** * Users: ~50–100 total rows based on office size.
- *Requests* Requests: Expected ~10–20 rows per user per month; total ~12,000 rows/year.
- **Limits:** `<max per user · enforced at app/db layer>`
- **Migration:** `<new table / altered table / backfill needed?>`

## § 11 · Dependencies, Risks, Open Questions

### Dependencies
- `<upstream API / service / team>`
- `<design handoff>`
- `<library / SDK>`

### Risks
- `<what could go wrong · likelihood · mitigation>`

### Open Questions
- `<unresolved decision>` — Owner: `<name>` — Deadline: `<date>`

## § 12 · Out of Scope (v1)

Explicit "we are NOT doing this" list. Each line potentially prevents a week of rework.

- `<adjacent feature a stakeholder may expect>`
- `<advanced capability for v2>`
- `<legacy platform support>`
- `<bulk / admin / power-user affordances>`

---

## Changelog

- `v0.1` · initial draft · `<author>` · `YYYY-MM-DD`
- `v0.5` · added NFRs, refined AC · `<author>` · `YYYY-MM-DD`
- `v1.0` · approved · `YYYY-MM-DD`

---

## Spec Author's Pre-Review Checklist

Tick before marking **Ready for Review**:

- [ ] Metadata block complete (title, status, version, author, reviewers, date, ticket)
- [ ] TL;DR is 2–3 sentences and stands alone
- [ ] Problem names whose pain · how big · with evidence (not the solution)
- [ ] Goals are measurable; non-goals are explicit
- [ ] 2–4 named personas with concrete details
- [ ] Functional requirements numbered (FR-01, FR-02…)
- [ ] Acceptance criteria in Given/When/Then; ≥1 edge per FR
- [ ] NFRs named in numbers, not adjectives
- [ ] UX/UI names every state (incl. error, loading, offline)
- [ ] Data model sketched — entities, fields, volumes, constraints
- [ ] Dependencies, risks, open questions each listed separately
- [ ] Out of scope is explicit and specific
- [ ] A mid-level engineer could start coding after reading this
- [ ] Reads end-to-end in < 20 minutes
- [ ] No adjectives a QA can't test ("fast", "intuitive", "user-friendly")
- [ ] Changelog present
