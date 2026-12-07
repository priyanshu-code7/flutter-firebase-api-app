# flutter-firebase-api-app

# Module 04: APIs, Firebase & Auth (Flutter Cloud App)

A mobile application built with **Flutter** that consumes external **REST APIs**, authenticates users via **Firebase Authentication**, and persists user-specific data in **Cloud Firestore**.

---

## Key Features
1. **REST API Integration:** Fetches and parses JSON payloads from `JSONPlaceholder` using Dart's `http` package.
2. **Firebase Authentication:** Full email/password user registration, login, session persistence (`authStateChanges`), and sign-out flow.
3. **Cloud Firestore Storage:** Stores user profile metadata and personal bookmarked API posts in real time.
4. **Security Validation:** Enforces user-isolated read/write permissions using Firestore Security Rules.

---
## App Screenshots

| Login & Registration (Firebase Auth) | REST API Feed | Cloud Firestore Database |
| :---: | :---: | :---: |
| ![Login Screen] | ![API Feed] | ![Firestore Console] |

### 1. Login & Registration (Firebase Auth)

<img width="604" height="759" alt="image_f4e9a8a0" src="https://github.com/user-attachments/assets/8986021e-3edd-4d94-bf1f-12aacb920271" />

### 2. REST API Feed

<img width="446" height="768" alt="image_bec47a5b" src="https://github.com/user-attachments/assets/6ce005e7-eb22-4af3-bc5e-eddbb2cc0253" />

### 3. Cloud Firestore Database

<img width="1191" height="634" alt="image_bd7a914e" src="https://github.com/user-attachments/assets/20923d57-fea9-42ba-b269-e36bb7a0e948" />


## Firebase Configuration Setup
1. Create a project in the [Firebase Console](https://google.com).
2. Enable **Authentication** -> **Sign-in method** -> **Email/Password**.
3. Enable **Cloud Firestore** in Production Mode.
4. Register your Android/iOS app in Firebase and place `google-services.json` (Android) or `GoogleService-Info.plist` (iOS) in the respective platform directories.
5. Run `flutter pub get` and `flutter run`.

---

## Firestore Collection Structure
```text
users (collection)
 └── {userId} (document)
      ├── email: string
      ├── createdAt: timestamp
      └── bookmarks (subcollection)
           └── {postId} (document)
                ├── postId: number
                ├── title: string
                ├── body: string
                └── savedAt: timestamp
```

---

## Firestore Security Validation Schema
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
 
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;

      match /bookmarks/{bookmarkId} {
        allow read, write: if request.auth != null
                           && request.auth.uid == userId
                           && request.resource.data.title is string
                           && request.resource.data.postId is number;
      }
    }
  }
}
```
