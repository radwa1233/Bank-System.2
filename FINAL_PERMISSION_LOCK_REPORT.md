# Final Permission Lock Report

This version locks permissions in two layers:

1. UI layer:
   - Users page requires Manage Users (64) or Super Admin (-1).
   - Add User requires Manage Users (64) or Super Admin (-1).
   - Clients page requires View (1); Add Account requires Create (2); Delete requires Delete (8).
   - Transactions page requires View (1); Add Transaction requires Create (2).
   - Reports page requires Reports (16).
   - Settings page requires Settings (32).

2. Firebase Rules layer:
   - admins collection can only be read/changed by self or Manage Users users.
   - accounts create/update/delete are controlled by Create/Edit/Delete.
   - transactions create is controlled by Create and transaction updates/deletes are blocked.
   - currencies write is controlled by Settings.

Permission numbers:
- -1 = Super Admin
- 1 = View
- 2 = Create
- 4 = Edit
- 8 = Delete
- 16 = Reports
- 32 = Settings
- 64 = Manage Users
