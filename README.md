# Pixavalley Android App

Android WebView wrapper for the hosted website.

- App name: Pixavalley
- Website: https://librarya.in/pix/

## Build APK
1. Open the **Actions** tab.
2. Select **Build Pixavalley APK**.
3. Click **Run workflow**.
4. When the run completes, download the **Pixavalley-APK** artifact and extract the APK.

The PHP website and database remain hosted on the web server. The APK loads the website over HTTPS. The current workflow signs the APK with a debug key for testing; Play Store distribution requires a separately configured release keystore.
