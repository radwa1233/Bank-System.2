# Final Extra Features Added

Added on top of the final permission + dark mode version:

1. Added a dedicated `profile.html` page for staff and customers.
2. Added Profile navigation link across pages.
3. Add Bank Account now automatically links `ownerUid` when the entered account email matches a registered customer email.
4. Dashboard quick create actions are hidden when the logged-in staff user does not have Create permission.
5. Reports and Settings pages now guard access with their matching numeric permissions.

Reminder: publish the included `firestore.rules` after uploading.
