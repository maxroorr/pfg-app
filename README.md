# PFG Android App

Official Android app for the **PFG** platform ([pfgchain.com](https://pfgchain.com)).

The app opens the live PFG website inside a fast native shell, so every update made on the website reaches app users instantly, with no reinstall needed.

## Download

Get the latest signed APK from the [Releases](https://github.com/maxroorr/pfg-app/releases/latest) page.

## How It Is Built

- **Language:** Java (Android SDK 34, minimum Android 7.0)
- **Build System:** Gradle 8.7
- **CI/CD:** GitHub Actions builds and signs a release APK on every push to `main` and publishes it as the latest release
- **Signing:** The permanent signing key is stored securely in GitHub Actions Secrets and is never committed to the repository

## Project Structure

| Path | Purpose |
| --- | --- |
| `app/src/main/java/com/pfgchain/app/MainActivity.java` | Main screen that loads the PFG platform |
| `app/src/main/AndroidManifest.xml` | App permissions and configuration |
| `.github/workflows/build.yml` | Automated build, signing and release |

---

Developed by [Masroor Shahani](https://github.com/maxroorr).
