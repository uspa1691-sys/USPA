# QUICK START GUIDE - TEZKOR BOSHLASH QO'LLANMASI

## English Version

### Prerequisites
1. Android Studio Arctic Fox or newer
2. JDK 17 or higher installed
3. Android SDK 34 installed
4. 5GB free disk space

### Step-by-Step Setup

#### Option 1: Using Android Studio (Recommended)

1. **Open Project**
   - Launch Android Studio
   - File → Open
   - Select PersonalInfoManager folder
   - Click "Trust Project" if prompted
   - Wait for Gradle sync (2-5 minutes on first sync)

2. **Run on Emulator**
   - Click Device Manager (right panel)
   - Create virtual device if needed
   - Select device
   - Press Run (green play button)

3. **Run on Physical Device**
   - Connect Android phone via USB
   - Enable USB Debugging on phone
   - Select device in "Select Deployment Target"
   - Press Run

#### Option 2: Using Command Line

```bash
# Navigate to project
cd PersonalInfoManager

# Build debug APK
./gradlew assembleDebug

# Wait for build to complete...
# APK location: app/build/outputs/apk/debug/app-debug.apk

# Install on connected device
./gradlew installDebug

# Launch app
adb shell am start -n com.personalinfo.manager/.MainActivity
```

### First Run Experience

1. **PIN Setup Screen**
   - App will show PIN creation screen
   - Enter any 4-digit number (e.g., 1234)
   - Confirm the PIN
   - Click "PIN yaratish" (Create PIN)

2. **Main Screen**
   - See empty list (no persons added yet)
   - Can now use app features

3. **Add Person**
   - Click "+ Ma'lumot qo'shish"
   - Fill in all required fields
   - Add photo (optional)
   - Save

## Uzbek Version - O'zbek Tilida

### Burun talab qilinadigan narsa

1. Android Studio Arctic Fox yoki yangroq versiyasi
2. JDK 17 yoki yuqori versiyasi o'rnatilgan bo'lishi
3. Android SDK 34 o'rnatilgan bo'lishi
4. 5GB bo'sh joy

### Qadim-qadim o'rnatish

#### Variant 1: Android Studio orqali (Tavsiyalangan)

1. **Loyihani Ochish**
   - Android Studio ochish
   - File → Open
   - PersonalInfoManager papkasini tanlash
   - "Trust Project" bosilsa bosing
   - Gradle sinkronizatsiyasini kutish (2-5 daqiqa)

2. **Emulyatorga Ishga Tushirish**
   - Device Manager bosish (o'ng panel)
   - Virtual qurilma yaratish
   - Qurilmani tanlash
   - Run bosish (yashil play tugmasi)

3. **Haqiqiy Telefonning Ishga Tushirish**
   - Telefonni USB orqali ulash
   - USB Debug-ni telefonda yoqish
   - Qurilmani "Select Deployment Target" da tanlash
   - Run bosish

#### Variant 2: Buyruq Satrida

```bash
# Loyiha jildasiga o'tish
cd PersonalInfoManager

# Debug APK yaratish
./gradlew assembleDebug

# Build tugatilishini kutish...
# APK joylashuvi: app/build/outputs/apk/debug/app-debug.apk

# Ulangan qurilmaga o'rnatish
./gradlew installDebug

# Appni ishga tushirish
adb shell am start -n com.personalinfo.manager/.MainActivity
```

### Birinchi Foydalanish

1. **PIN Yaratish Ekrani**
   - App PIN yaratish ekranini ko'rsatadi
   - Istalgan 4 raqamli raqam kiriting (masalan: 1234)
   - PIN-ni tasdiqlang
   - "PIN yaratish" bosing

2. **Asosiy Ekran**
   - Bo'sh ro'yxat ko'rinadi (hali shaxs qo'shilmagan)
   - Endi app xususiyatlarini ishlatsa bo'ladi

3. **Shaxs Qo'shish**
   - "+ Ma'lumot qo'shish" tugmasini bosing
   - Barcha majbur maydonlarni to'ldiring
   - Rasm qo'shish (ixtiyoriy)
   - Saqlash

---

## Troubleshooting / Muammolarni Hal Qilish

### Problem: Gradle Sync Fails

**Solution:**
```bash
# Terminal da
cd PersonalInfoManager
./gradlew clean
rm -rf .gradle
./gradlew build
```

### Problem: App Won't Install

Check:
- Phone connected: `adb devices`
- SDK version: min API 24
- Uninstall old: `adb uninstall com.personalinfo.manager`

### Problem: App Crashes

Check:
- Clean rebuild: `./gradlew clean assembleDebug`
- Clear cache: Android Studio → File → Invalidate Caches

### Problem: Database Issues

In Android Studio:
- Device Explorer (bottom left)
- data/data/com.personalinfo.manager/databases
- Right-click → Delete

---

## File Size After Build

- Debug APK: 50-70 MB
- Release APK: 15-25 MB

## Supported Devices

- Minimum Android: 7.0 (API 24)
- Target Android: 14 (API 34)
- Tablets: Supported with responsive UI

## For Developers / Dasturchilar Uchun

### Project Structure
```
PersonalInfoManager/
├── app/
│   ├── src/main/kotlin/  ← Source code
│   ├── src/main/res/     ← Resources
│   └── build.gradle.kts  ← Dependencies
├── build.gradle.kts      ← Root config
└── README.md
```

### Key Technologies
- Jetpack Compose (UI)
- Room Database (Local Storage)
- Kotlin Coroutines (Async)
- Material3 Design

### Hot Changes
After modifying code, use:
- Hot Reload: Ctrl+\ (Cmd+\ on Mac)
- Rebuild: Ctrl+B (Cmd+B on Mac)

---

## Support

For errors, check:
1. Android Studio Logcat (View → Tool Windows → Logcat)
2. Device Manager for emulator status
3. Console output for build errors

Good luck! / Omad tilayman! 🚀
