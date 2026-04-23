# Admin View
***1.TL;DR***
The admin view will enable the primary users to manage stock levels, add new product listings, fulfill employee requests, and place administrative orders.

***2. Problem Statement***
***User segment:***
- administrative heads.
***Pain point.***
- Currently, there is no interface to update stock levels or approve employee requisitions, leading to inventory data becoming stale.

***3. Scope & Out of scope:***
***Scope***
- Automatic assignment of the first logged-in user as "Admin."
- Add/Edit item details and quantities.
- Review and "Accept" employee requests.
- Admins can use the same request flow as employees.

***Out of scope***
- Bulk CSV upload for items (v1 will be manual entry).
- Automated low-stock email alerts.
- Advanced reporting/analytics dashboards.

***4. Users & Personas***
- **User 1**: As an admin I want to be able to see the stock levels and there should be a simple "approve" button for pending requests.
- **User 2**: As an admin I should be able to request items for myself and approve the request order for myself.
- **User 3**: As an admin I want to be able to add new items to the catalog with their quantity, which will then be visible to the employee's dashboard.

***5. Functional Requirements***
- The system shall check the Users table; if empty, the first user authenticated via Microsoft SSO is automatically assigned the Admin role.
- Admins can create new items by entering a Title, Description, and Initial Stock Quantity.
- Admins can update the "Number of items available" for existing listings.
- Admins can submit their own requisitions, following the same business logic as employees but with auto-approval capability.
- Admins shall see a list of "Pending" requests from employees and have the ability to "Accept" or "Reject" them.

***6. Acceptance Criteria***
***AC-01***.
-Given the database is empty.
-When a user successfully logs in via Microsoft SSO.
-Then the system assigns them role_id: 1 (Admin) and redirects them to the Admin Dashboard.
***AC-02***.
-Given I am on the "Manage Inventory" page.
-When I update the stock count for "Laptop Charger" from 5 to 10.
-Then the public catalog immediately displays "10 available" to all users.
***AC-03***.
-Given an employee has submitted a request for a "Wireless Mouse."
-When I click "Accept" in the Admin Request queue.
-Then the item's available stock decreases by 1, and the request status changes to "Completed."

7. ***Non-Functional Requirement***.
- Stock levels cannot be negative. The system must block "Accept" if stock < requested amount.
- Role-based Access Control (RBAC) must block non-admins from accessing /admin/* routes.
- If two admins edit the same stock item, the "Last Save Wins" or a locking mechanism should apply.

8. ***UX & UI***
- New navigation links: Dashboard, Inventory Catalog, Employee Requests.
-Items in the admin list show a clear numeric badge (e.g., "Qty: 24") with +/- buttons for quick updates.
- A table view showing: User Name | Item Requested | Date | Actions (Accept/Reject).

9. ***Data Model***
```
Table Items {
  id uuid [pk]
  name varchar
  description text
  current_stock int
  created_by uuid [fk] // Tracks which admin added the item
}

Table Requests {
  id uuid [pk]
  user_id uuid [fk]
  item_id uuid [fk]
  status varchar // "Pending", "Accepted", "Rejected"
  updated_at timestamp
}
```
