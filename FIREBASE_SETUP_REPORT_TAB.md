# Move app: Report tab + Firebase setup

## What changed
- Added `src/app/report.tsx` with a report submission form.
- Added the Report tab to native Android/iOS navigation and web navigation.
- Added `src/lib/firebase.ts` for Firebase initialization.
- Added Firestore submission to the `reports` collection.
- Added Firebase SDK to `package.json`.

## 1. Install dependencies
Open a terminal in the `move` project folder and run:

```bash
npm install
```

## 2. Create/configure Firebase
1. Open https://console.firebase.google.com/ and create or select a Firebase project.
2. Add a Web App from Project Overview (the Firebase JS SDK configuration is used by Expo).
3. Open Build -> Firestore Database -> Create database.
4. Copy the Firebase web app configuration values.
5. Copy `.env.example` to a new file named `.env`.
6. Replace each placeholder in `.env` with the matching Firebase value.

Required environment variable mapping:
- `apiKey` -> `EXPO_PUBLIC_FIREBASE_API_KEY`
- `authDomain` -> `EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `projectId` -> `EXPO_PUBLIC_FIREBASE_PROJECT_ID`
- `storageBucket` -> `EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET`
- `messagingSenderId` -> `EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `appId` -> `EXPO_PUBLIC_FIREBASE_APP_ID`

## 3. Firestore rules
The form writes documents to the `reports` collection. Do not leave a public write rule
enabled in a production app. For a real deployment, add Firebase Authentication and
restrict writes to authenticated users, plus suitable validation/rate limiting.
For a class demo, configure Firestore rules deliberately for your testing setup rather
than blindly publishing an unrestricted database.

## 4. Run the app
```bash
npx expo start -c
```

Open the app on your phone. Tap Report, fill the fields, and submit. A successful
submission creates a document in Firestore -> Data -> reports.

## Notes
- The Firebase project credentials are intentionally not included in this ZIP.
- The form cannot save to Firebase until you create `.env` with your own project values
  and enable Firestore.
- `.env` should not be committed to a public GitHub repository.
