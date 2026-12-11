# Firebase setup for Hyakunin Isshu Battle

The site remains on GitHub Pages. The battle page uses Firebase Realtime Database and Firebase Anonymous Authentication so players do not need Google/email/password sign-in.

## 1. Create a Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. In Project settings, add a Web app and copy its Firebase config.
3. In Authentication > Sign-in method, enable **Anonymous**.
4. In Realtime Database, create a database. Choose a region and copy the database URL.

## 2. Add the config
Open `battle.html` in GitHub and replace the placeholder values in `firebaseConfig`:
- `YOUR_API_KEY`
- `YOUR_PROJECT_ID` (also in authDomain and databaseURL)
- `YOUR_APP_ID`

Use the exact values shown by Firebase. The databaseURL must be the exact URL for the database region you created.

## 3. Realtime Database rules
For an initial friends-only prototype, use authenticated access (anonymous users count as authenticated). Do not use public read/write rules.

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": "auth != null",
        ".write": "auth != null && ((!data.exists() && newData.child('host').val() === auth.uid) || (data.exists() && data.child('host').val() === auth.uid))",
        "members": {
          "$uid": {
            ".write": "auth != null && (auth.uid === $uid || auth.uid === data.parent().parent().child('host').val())"
          }
        },
        "game": {
          "answered": {
            "$uid": {
              ".write": "auth != null && auth.uid === $uid && !data.exists()"
            }
          },
          "winner": {
            ".write": "auth != null && !data.exists() && newData.val() === auth.uid"
          }
        },
        "messages": {
          "$messageId": {
            ".write": "auth != null && newData.child('uid').val() === auth.uid && newData.child('text').isString() && newData.child('text').val().length <= 180"
          }
        }
      }
    }
  }
}
```

These starter rules are suitable only for a small trusted-friends test. Before sharing widely, tighten validation and moderation rules. Never put a service-account key or private server secret in this public repository. Firebase web config is intended for client apps; protect data with database rules.

## 4. Publish
Commit the config change to the `main` branch. GitHub Pages will publish the updated `battle.html` automatically. Test with two separate browsers/devices.

## Current prototype notes
- No email, password, or Google login screen; Firebase creates an anonymous user ID in the background.
- Room code, host settings, participant list, chat and question state use Realtime Database.
- This is an early prototype. Add stronger server-side validation, room expiry/cleanup, answer validation and abuse controls before public release.
