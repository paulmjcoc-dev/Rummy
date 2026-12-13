# Rummy Tracker (Android app via Capacitor)

- App name: **Rummy Tracker**
- Package ID: **com.rummytracker.app**
- App icon: fanned playing cards on blue (already set in `android/app/src/main/res/mipmap-*`)
- The app itself: `www/index.html` (HTML, CSS and JavaScript in one file)

## Build the APK on GitHub (no Android Studio needed)
1. Create a new repository on github.com (private is fine).
2. Upload all files and folders from this project, keeping the folder structure
   (including the hidden `.github` folder and the `android` folder).
3. Go to the **Actions** tab. If asked, click "I understand my workflows, go ahead and enable them".
4. Choose **Build Debug APK** in the left list, then **Run workflow**.
5. Wait about 5 to 8 minutes for a green tick, then open the finished run.
6. Under **Artifacts**, download **rummy-tracker-debug-apk** (a zip). Unzip it to get `app-debug.apk`.
7. Copy the APK to your Android phone and install it (allow "Install unknown apps" when asked).

## Changing the app later
- Edit `www/index.html`, upload it to GitHub, and run the workflow again.
- Name: change `app_name` and `title_activity_main` in `android/app/src/main/res/values/strings.xml`
  and `appName` in `capacitor.config.json`.
- Package ID: change it in `capacitor.config.json`, `android/app/build.gradle` (applicationId and namespace),
  `strings.xml`, and move `MainActivity.java` to the matching folder with a matching `package` line.
- Icon: replace the PNG files in `android/app/src/main/res/mipmap-*` (and the colour in `values/ic_launcher_background.xml`).

This builds a debug APK for your own devices. A Play Store release needs a signed release build.
