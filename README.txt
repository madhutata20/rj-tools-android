RJ TOOLS - ANDROID APP (source project)

This folder is a complete Android app. It shows your RJ Tools website from inside the app
(the whole site is stored in the app, so it opens offline), saves downloads with Android's
"Save as" screen, and asks for camera / microphone permission only when a tool needs it.

EASIEST WAY TO GET THE APK (no Android Studio, free):
 1. Make a free account at github.com and create a new repository (any name, can be Private).
 2. On a computer, open the repository, click "Add file" > "Upload files", and drag in
    EVERYTHING inside this folder (app, .github, build.gradle, gradle.properties, settings.gradle).
    Keep the folders. Click "Commit changes".
    (Make sure the ".github" folder came across - it holds the build recipe.)
 3. Open the "Actions" tab. "Build RJ Tools APK" starts by itself (about 5 minutes).
    If it doesn't, click it > "Run workflow".
 4. When it shows a green tick, open the run, scroll to "Artifacts", download "RJ-Tools-apk".
 5. Unzip it. Send app-debug.apk to your phone and open it. Allow "Install unknown apps" when asked.

WITH ANDROID STUDIO: File > Open this folder > Build > Build APK(s).

UPDATING THE APP LATER: replace app/src/main/assets/www/index.html with the new site file
(the "index.html" from your website zip), raise versionCode in app/build.gradle, build again.

NOTE: this APK is signed with a debug key - fine for installing on your own phone and sharing.
For Google Play you need a release key; ask Claude to add that.
