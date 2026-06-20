# Currency Firebase Fix

- currency.html now reads rates from Firestore collection `currencies`.
- If `currencies` is empty, a user with Settings permission seeds default currency documents automatically.
- Documents use currency code as document ID, for example `USD`, `EUR`, `EGP`.
- Converter uses the Firestore data instead of only hardcoded browser data.
