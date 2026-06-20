# NOVA BANK debug report

## Fixed before final GitHub upload

1. GitHub Pages login/logout
- `index.html` exists and is the login page.
- All logout redirects now go to `index.html`.
- No remaining references to `loginPage.html` for navigation.

2. Users page
- `users.html` now shows staff only from `admins`.
- `customers` are counted separately and no longer appear as system users.
- Add User modal is connected to the existing CSS classes.
- Add User uses a secondary Firebase Auth app so the current admin session is not replaced.
- New staff are created in Firebase Authentication and then saved in Firestore `admins`.

3. Permissions
- Permissions are now saved as a number, matching the old backend style:
  - `-1` = all permissions
  - `1` = View
  - `2` = Create
  - `4` = Edit
  - `8` = Delete
  - `16` = Reports
  - `32` = Settings
  - `64` = Manage Users
- Basic employee saves `3`.
- Manager saves `67`.
- Super Admin saves `-1`.
- Custom permissions add the selected numbers together.
- Firestore Rules now allow managing staff only when `permissions == -1` or `permissions >= 64`.

4. Transaction privacy
- New transactions now save `fromOwnerUid` and `toOwnerUid`.
- Customer My Account reads only transactions connected to that customer.
- Firestore Rules no longer allow every signed-in customer to read all transactions.

## Checked
- No missing local files referenced by HTML imports, links, or images.
- No remaining `loginPage.html` navigation references.
- Firebase collections used by the app are:
  - `admins`
  - `customers`
  - `accounts`
  - `transactions`
  - `currencies`

## Important after upload
1. Upload the contents of the `Bank system` folder to GitHub.
2. In Firebase Console, publish the included `firestore.rules`.
3. Make sure Email/Password is enabled in Authentication.
4. Make sure the first admin has:
   - collection: `admins`
   - document ID: same UID as Authentication user
   - `permissions` type: number
   - `permissions` value: `-1`
