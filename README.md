# letsalllovelain

## Firebase setup

The forum uses Firebase Authentication for email/password accounts and
Cloud Firestore for public posts. The Firebase web API key is necessarily
visible to site visitors; restrict it in Google Cloud Console to this site's
HTTP referrers and only the APIs this app uses. Do not treat it as an
authorization secret.

1. Enable the Email/Password provider in Firebase Authentication.
2. Add a repository Actions variable named `FIREBASE_CONFIG_JSON` containing
   the Firebase web app configuration JSON (`apiKey`, `authDomain`,
   `projectId`, `appId`, and any other standard config fields). The deploy
   workflow writes the ignored `config.js` into the Pages artifact.
3. Deploy the Firestore rules in `firestore.rules` using the Firebase CLI:
   `firebase deploy --only firestore:rules --project <your-firebase-project-id>`.
4. Restrict the Firebase API key to the GitHub Pages/custom domain and required
   Firebase APIs. Rotate the key that was committed previously before treating
   this incident as resolved.
5. The old forum stored passwords as plaintext documents in the Firestore
   `users` collection. Delete those documents and have users register again
   through Firebase Authentication; do not migrate or reuse those passwords.

The config is public in the deployed browser bundle by design. Firestore
security depends on Authentication and the deployed rules, not on concealing
the web API key.
