# BISE Mardan Android App

**Welcome to BISE Mardan**  
**Powered by Bakhtawar Khan**

An Android WebView app that provides quick access to BISE Mardan's online services and official website links.

## Included
- Blue and gold welcome screen and branded home page
- BISE Mardan welcome artwork stored locally in `app/src/main/assets/welcome-screen.png`
- Custom Android launcher icon
- Searchable service cards
- Quick links for official website, sitemap and downloads
- Results, roll number slips, admissions, migration, re-totaling, institute portal, notifications, scholarships, modal papers, fee structure, certificates/DMC and contact/help links
- GitHub Actions workflow to build a debug APK and upload it as an artifact

## Build with Android Studio
1. Open the extracted project folder (the folder containing `settings.gradle.kts`).
2. Use JDK 17 and allow Gradle sync to finish.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

## Build on GitHub
1. Create a public repository named `BISE-Mardan-App`.
2. Upload the contents of this ZIP to the repository root (not the ZIP file itself).
3. Open **Actions** and run **Build BISE Mardan Android App** (or push to `main`).
4. Download `BISE-Mardan-debug-APK` from the completed workflow run's Artifacts section.

## Important
This is an independent app and is not an official BISE Mardan publication. The welcome artwork is a design asset, not a verified official board seal. Confirm official branding permissions before public distribution. External links are controlled by the Board and may change.
