# EarnDaily9ja Android App

A WebView-based Android app for https://Earndaily9jaa.com.ng

---

## Requirements

- Android Studio (latest recommended: Hedgehog 2023.1.1+)
- Java 8 or above
- Android SDK (API 21+)

---

## How to Build the APK

### Step 1 — Open in Android Studio
1. Open Android Studio
2. Click **File → Open**
3. Select this `EarnDaily9ja` folder
4. Wait for Gradle sync to complete

### Step 2 — Build Debug APK (for testing)
- Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**
- APK will be at: `app/build/outputs/apk/debug/app-debug.apk`

### Step 3 — Build Release APK (for Play Store / distribution)
1. Go to **Build → Generate Signed Bundle / APK**
2. Choose **APK**
3. Create or use an existing **Keystore** (keep it safe!)
4. Fill in alias, passwords
5. Choose **release** build variant
6. Click **Finish**
7. APK will be at: `app/build/outputs/apk/release/app-release.apk`

---

## App Features

- ✅ Loads https://Earndaily9jaa.com.ng in a full-screen WebView
- ✅ Back button navigation support
- ✅ Progress bar while pages load
- ✅ JavaScript enabled
- ✅ File upload support (for forms)
- ✅ External links open in browser
- ✅ Deep link support (https://earndaily9jaa.com.ng)
- ✅ Portrait orientation lock
- ✅ Custom app icon (all mipmap sizes)
- ✅ Dark navy theme matching your brand

---

## Package Info

| Field | Value |
|-------|-------|
| Package Name | `com.earndaily9ja.app` |
| App Name | EarnDaily9ja |
| Min Android | 5.0 (API 21) |
| Target Android | 14 (API 34) |
| Version | 1.0 (code 1) |

---

## Changing the URL

Open `MainActivity.java` and change this line:
```java
private static final String HOME_URL = "https://Earndaily9jaa.com.ng";
```
