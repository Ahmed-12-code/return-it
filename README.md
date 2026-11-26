# ReturnIt

A university lost and found mobile app. Students report lost or found items, and an admin dashboard shows items and users.

<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" /> 

> **This is a fork** of [0Hassan-Mohammed0/return-it](https://github.com/0Hassan-Mohammed0/return-it). The project was written by the upstream authors, and all credit goes to them. This fork is kept for reference.

## Features (from the source)

- Register, log in, forgot password, and email OTP verification
- Lost items and found items screens
- Item, request, notification and user models
- Admin area with a dashboard, items screen and users screen
- Cloud Firestore for data and Firebase Authentication for accounts (see `firestore.rules`)

## Tech

Flutter and Dart. Packages from `pubspec.yaml`: firebase_core, cloud_firestore, firebase_auth, email_otp, crypto, google_fonts, intl, shared_preferences.

## Run

You need the Flutter SDK (Dart 3) and a Firebase project configured for the app.

```bash
git clone https://github.com/Ahmed-12-code/return-it.git
cd return-it
flutter pub get
flutter run
```

Android, iOS, web, Linux, macOS and Windows runner folders are included.
