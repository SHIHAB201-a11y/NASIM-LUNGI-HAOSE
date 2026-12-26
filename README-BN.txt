NASIM LUNGI HOUSE — GitHub Pages package

WHAT IS INCLUDED
- index.html: public shop
- admin.html: admin dashboard
- firebase-config.js: supplied Firebase web app configuration and admin UID
- database.rules.json: Firebase Realtime Database security rules
- catalog-seed.json / catalog.js: 108 starter catalog entries
- style.css, store.js, admin.js

IMPORTANT SETUP (one-time)
1. Extract this ZIP on your computer.
2. Upload ALL FILES INSIDE the extracted folder to the ROOT of the GitHub repository (not the ZIP itself).
3. In Firebase Console > Realtime Database > Rules, replace the rules with the contents of database.rules.json and click Publish.
   GitHub Pages cannot publish Firebase database rules. This is a separate one-time Firebase Console step.
4. Firebase Authentication > Sign-in method: make sure Email/Password is enabled.
5. Firebase Authentication > Users: use the existing email/password account whose UID was supplied. Do not create a second account.
6. After GitHub Pages is enabled, public shop URL is https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY/
   Admin URL is the same URL plus admin.html

ADMIN
- Log in with the existing Firebase Authentication email and password.
- Confirm the UID matches the configured admin UID. Other accounts are denied.
- In Admin > Products click “১০৮টি ক্যাটালগ Firebase-এ যোগ করুন” once.
- Starter products are sample catalog entries with placeholder visual swatches, not real product photographs. Set actual prices, stock and photos before taking real orders.

PAYMENTS
- Cash on delivery is available.
- Online payment in this starter package is MANUAL verification only. Enter a business payment number in Admin > Shop Settings. It does NOT automatically collect or verify bKash/Nagad payments. Automated gateway payment requires a merchant account and API credentials from the provider.
- Never put private service-account keys, passwords, or payment gateway secrets in GitHub files.

DELIVERY
- Courier and own delivery choices are available. Configure charges, coverage and expected delivery times in Shop Settings / customer communication.

LIMITATIONS
- This is a static GitHub Pages storefront connected to Firebase Realtime Database. It does not include a server-side payment gateway, courier API booking, image upload storage, or automatic SMS/WhatsApp notifications.
- Customer tracking uses order ID. Public order creation and admin-only order reading depend on the Firebase rules being published correctly.
- Test with a small test order before sharing the shop link publicly.
