# Last Time

A tiny Android app that answers "Did I already do that?"

Tap **Done** whenever you lock the door, take your medicine, water the plants, or change the bedsheets. Later, one glance tells you exactly how long ago it was. Routines with a repeat schedule turn coral when they're overdue.

- Works fully offline. No account, no ads, no tracking.
- Keeps a history for every routine, with average gaps and back-dated entries.
- Undo after every action.
- Backup and restore through copy and paste.

## Get the APK

Open the **Releases** page on your phone, download `LastTime.apk`, and install it. Every push to `main` builds a new APK through GitHub Actions.

## Build it yourself

You need Android Studio, or JDK 17 with the Android SDK. Run:

```
gradle assembleRelease
```

The app itself is `app/src/main/assets/index.html`. `MainActivity.java` is a thin WebView shell around that page.
