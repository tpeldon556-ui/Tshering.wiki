#  `<Inventory>` · v<0.1>
**Login**
---


| Field | Value |
|---|---|
| **Title** | `<Login>` |
| **Status** | Draft |
| **Version** | `0.1` |
| **Author(s)** | `<Tshering Peldon>` |
| **Reviewers** | Dev lead · QA lead · Design lead ·  |
| **Last updated** | `2026-04-22` |
| **Ticket / epic** | `<JIRA-123 / LIN-456>` |

## § 02 · TL;DR

Building a login feature with Microsoft SSO authentication. Ships v1 for internal testing by the end of April.

## § 03 · Problem Statement

- **User segment:** All office employees and administrative staff


## § 04 · Scope & out of scope

### Scope 
- Easy login ·credentials handled via Microsoft SSO 
- Session management .the system will log out the user after 15 minutes of inactivity

### Out of scope
- Not: Logging in with Gmail.
- Not: local password database. No need to create a password storage as Microsoft SSO will handle it.
- Not: Profile editing. users will not be able to update their username and photos on the website as the information from their Microsoft account will be used.

## § 05 · Users & Personas

### As a user - as an employee I want to log in the portal with my Microsoft account with a simple click to view my specific order history and submit new requests.

### As a user - as an admin I want to enter the portal to manage system-wide requisitions and sync employee data, ensuring all department requests are tracked accurately.

### As a user - as an admin I want to be able to order items for myself, thus  I should be able to approve the order items and accept order request for myself.

### Edge — Low-Bandwidth User
- context . Field staff on 3G network
- Needs the app to remain functional and login within 5 seconds despite slow connectivity 

## § 06 · Functional Requirements

- **FR-01** · `<Microsoft SSO Login>` — As a user, I want to log in using my Microsoft account, so that I don't have to manage another password and it is more secure.
- **FR-02** · `<Visual Catalog>` - As an employee, I want to see items with emojis (e.g., 📝, 🖊️), so that I can quickly identify supplies. 
- **FR-03** · `<Stock Management>` - As an admin, I want to add or edit inventory, so that the catalog remains accurate.
- **FR-04** . `<Auto logout>` - As a security conscious user, I want the  system to log me out after 15 minutes of inactivity, so that my account stays safe.
- **FR-05** . Admin - as an admin, I want to be able  submit my own requisitory.

## § 07 · Acceptance Criteria

### AC-01 · `<Microsoft Authentication>`
- **Given** I am on the login page.
- **When** I click "Login with Microsoft" and enter valid credentials.
- **Then** I am redirected to my specific dashboard in either employee or administration.

### AC-02 · `<Role Restriction>`
- **Given** I have successfully authenticated via SSO.
- **When** The system checks my Microsoft Entra ID (Azure AD) groups.
- **Then** I am granted access only to the features assigned to my role (e.g., Admins see "HR Sync," Employees see "Order History").

### AC-03 · `<Error Messaging>`.
- **Given** A database connection failure.
- **When** I click the "Submit" button.
- **Then** The screen displays "Try again / Contact support" and does not create a duplicate entry.
### AC-04 . **Session Timeout**
- **Given** I am logged into the portal.
- **When** There is no mouse or keyboard activity for 15 minutes.
- **Then** The system terminates the session and redirects me to the login page with a "Session Expired" message.

## § 08 · Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Performance** | p95 response time for page loads; Login < 2s (5G) / < 5s (3G). |
| **Security** | Microsoft SSO; No cross-role account leakage. |
| **Reliability** | "Submit" button disabled on first click to prevent administrative spam. |
| **Accessibility** | The login button should be on the middle of the page. |
| **Scalability** | 30 concurrent users without degradation |
| **Compatibility** | iOS · Android . Windows |
| **Session** | Absolute session timeout after 15 minutes of idle time |


## § 09 · UX & UI

- **Entry Point**: A clean, centered landing page with the company logo.

- **Primary Call to Action (CTA)**: A single, prominent button: "Sign in with Microsoft" (using the official Microsoft brand guidelines/logo).

**States to Cover:**

**Loading State**: A skeleton screen or branded spinner while the SSO redirect is processing.

**Error State**: Inline alerts for "Unauthorized Domain" or "Network Timeout."

**Timeout Notification**: A modal popup appearing at the 14-minute mark: "Your session is about to expire. Click anywhere to stay logged in."

**UI Constraints**: Mobile-first responsive design. The login button must be a minimum of 44px in height to ensure "fat-finger" accessibility for field staff.


## § 10 · Data Model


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
- *Requests*: Expected ~10–20 rows per user per month; total ~12,000 rows/year.
- **Limits:**  Inventory: Enforced at the DB layer (stockQty >= 0).
- *Requests:*  App-layer enforcement: "Submit" button disabled after first click to prevent duplicate POST requests.
- **Migration:** * New Tables: All tables are new for V1.

- *Auth Migration:* *No password backfill needed as authentication is strictly outsourced to Microsoft SSO.

- *Security:* Indexing on microsoftId to ensure 2s-5s login performance targets.

## § 11 · Dependencies, Risks, Open Questions

### Dependencies
- Identity API for SSO.

### Risks
- Risks: Network latency in remote areas causing SSO timeouts (Mitigation: 3G/5G specific performance targets).


---

