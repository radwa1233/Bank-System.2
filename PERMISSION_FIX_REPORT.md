# Permission Fix Report

This version fixes the issue where employees without permissions could still create accounts or transactions.

## Numeric permissions
- `-1` = all permissions
- `1` = View
- `2` = Create
- `4` = Edit
- `8` = Delete
- `16` = Reports
- `32` = Settings
- `64` = Manage Users

## What changed
- `auth.js`: added shared `PERMS` and `hasPermission()` helpers.
- `clients.html`: Add Bank Account button is hidden unless the staff profile has Create permission. Save is blocked without Create. Delete is blocked without Delete.
- `transactions.html`: Deposit / Withdraw / Transfer controls are disabled unless the staff profile has Create permission.
- `firestore.rules`: server-side Firestore rules now enforce the same permission bits. UI hiding is not the only protection anymore.

## Important
After uploading this version to GitHub, copy `firestore.rules` into Firebase Console > Firestore Database > Rules, then click Publish.
