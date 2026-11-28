<div align="center">

<a href="https://pfgchain.com"><img src="assets/readme-hero.png" width="100%" alt="PFG Global in your pocket — the official Android app for Prize Fund Global"></a>

<br><br>

# PFG Android App

<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=22&duration=2600&pause=900&color=F5B806&center=true&vCenter=true&width=720&lines=Buy.+Stake.+Build+Your+PFG+Team.;The+Live+Platform+In+Your+Pocket;Every+Update+Reaches+You+Instantly" alt="Buy. Stake. Build Your PFG Team. · The Live Platform In Your Pocket · Every Update Reaches You Instantly"></p>

**The official Android app for [Prize Fund Global](https://pfgchain.com) — the live PFG platform in a fast native shell.**

<a href="https://github.com/maxroorr/pfg-app/releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20APK-F5B806?style=for-the-badge&logo=android&logoColor=040A1C&labelColor=0B1226" alt="Download the latest APK"></a>
<a href="https://pfgchain.com"><img src="https://img.shields.io/badge/Website-pfgchain.com-0B1226?style=for-the-badge&logo=googlechrome&logoColor=F5B806" alt="pfgchain.com"></a>

<img src="https://img.shields.io/github/v/release/maxroorr/pfg-app?style=flat-square&color=F5B806&labelColor=0B1226&label=Release" alt="Latest release">
<img src="https://github.com/maxroorr/pfg-app/actions/workflows/build.yml/badge.svg" alt="Build status">
<img src="https://img.shields.io/badge/Android-7.0%2B-F5B806?style=flat-square&labelColor=0B1226&logo=android&logoColor=F5B806" alt="Android 7.0 and above">
<img src="https://img.shields.io/badge/Java-SDK%2034-F5B806?style=flat-square&labelColor=0B1226&logo=openjdk&logoColor=F5B806" alt="Java, Android SDK 34">

</div>

<br>

## Why An App

| | |
|---|---|
| ⚡ **Always Up To Date** | The app opens the live PFG platform, so every update on pfgchain.com reaches app users instantly — no reinstall needed. |
| 🔐 **Signed Releases** | Every APK is signed with the same permanent key, so updates install cleanly over the previous version. |
| 📎 **File Uploads** | Upload documents and images from your phone straight into the platform. |
| 🤖 **Built Automatically** | GitHub Actions builds, signs and publishes a fresh APK on every change. |

<br>

## Install

1. Open the [latest release](https://github.com/maxroorr/pfg-app/releases/latest) on your Android phone and download `pfg.apk`.
2. Open the file and allow installs from your browser when Android asks.
3. Sign in with your PFG account — or create one at [pfgchain.com](https://pfgchain.com).

<br>

## The PFG Family

<p>
<a href="https://pfgchain.com"><img src="https://img.shields.io/badge/PFG%20Global-pfgchain.com-F5B806?style=flat-square&labelColor=0B1226" alt="PFG Global"></a>
<a href="https://prizefundglobal.com"><img src="https://img.shields.io/badge/Prize%20Fund%20Global-prizefundglobal.com-F5B806?style=flat-square&labelColor=0B1226" alt="Prize Fund Global"></a>
<a href="https://pfgaibot.com"><img src="https://img.shields.io/badge/PFG%20AI%20Bot-pfgaibot.com-F5B806?style=flat-square&labelColor=0B1226" alt="PFG AI Bot"></a>
</p>

<br>

## How It Is Built

- **Language:** Java (Android SDK 34, minimum Android 7.0)
- **Build System:** Gradle 8.7
- **CI/CD:** GitHub Actions builds and signs a release APK on every push to `main` and publishes it as the latest release
- **Signing:** The permanent signing key is stored securely in GitHub Actions Secrets and is never committed to the repository

| Path | Purpose |
| --- | --- |
| `app/src/main/java/com/pfgchain/app/MainActivity.java` | Main screen that loads the PFG platform |
| `app/src/main/AndroidManifest.xml` | App permissions and configuration |
| `.github/workflows/build.yml` | Automated build, signing and release |

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:040A1C,100:F5B806&height=140&section=footer&text=PFG%20Global&fontSize=26&fontColor=FFFFFF&fontAlignY=72" width="100%" alt="">

<div align="center">
<sub>Developed by <a href="https://github.com/maxroorr">Masroor Shahani</a> for Prize Fund Global · <a href="https://pfgchain.com">pfgchain.com</a></sub>
</div>
