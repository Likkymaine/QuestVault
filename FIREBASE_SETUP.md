# Connect QuestVault to Firebase

1. Create a Firebase project and register a Web app.
2. Enable **Authentication → Email/Password**, then create one administrator user.
3. Enable **Firestore Database** and **Storage**.
4. Copy the Web app config into `firebase-config.js`, including the administrator's email address.
5. In Authentication settings, add your deployed GitHub Pages URL to **Authorized domains**.

Use these Firestore rules (replace the email address):

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /pastQuestions/{question} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.email == 'your-admin@email.com';
    }
  }
}
```

Use these Storage rules (replace the email address):

```text
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /past-questions/{fileName} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.email == 'your-admin@email.com';
    }
  }
}
```

