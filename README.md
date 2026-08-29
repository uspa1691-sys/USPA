# Shaxsiy Ma'lumot Boshqaruvi - Personal Information Manager

Xavfsiz va maxfiy shaxsiy ma'lumotlar boshqaruvi uchun Android ilova.

A secure and private personal information management application for Android.

## Features / Xususiyatlar

- ✅ **PIN-based Authentication** - PIN-asosiy autentifikatsiya
- ✅ **Secure Local Storage** - Xavfsiz mahalliy saqlash
- ✅ **Photo Management** - Rasm boshqaruvi
- ✅ **Custom Fields** - Shaxsiy maydonlar
- ✅ **Full Dark Mode** - To'liq qora rejim
- ✅ **Search Functionality** - Qidiruv xususiyati
- ✅ **Edit & Delete** - Tahrirlash va o'chirish
- ✅ **Offline-First** - Tarmoqqa bog'liq emas

## Prerequisites / Talablar

- Android Studio (Arctic Fox or later)
- JDK 17 or higher
- Gradle 8.0+
- Android SDK 34 (API Level 34)
- Minimum SDK: API Level 24 (Android 7.0)

## Installation / O'rnatish

### 1. Clone or download the project
```bash
# If cloning from repository
git clone <repository_url>
cd PersonalInfoManager
```

### 2. Open in Android Studio
- Open Android Studio
- Click "Open" and select the PersonalInfoManager folder
- Wait for Gradle sync to complete

### 3. Build the Application

#### Debug APK
```bash
# Using Android Studio
- Click Build -> Build Bundle(s) / APK(s) -> Build APK(s)
```

```bash
# Using command line
./gradlew assembleDebug
# APK will be generated at: app/build/outputs/apk/debug/app-debug.apk
```

#### Release APK
```bash
# Create a keystore file first (if not existing)
keytool -genkey -v -keystore my-release-key.keystore -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias

# Build release APK
./gradlew assembleRelease \
  -Pandroid.injected.signing.store.file=my-release-key.keystore \
  -Pandroid.injected.signing.store.password=your_password \
  -Pandroid.injected.signing.key.alias=my-key-alias \
  -Pandroid.injected.signing.key.password=your_key_password
```

### 4. Install on Device/Emulator
```bash
# Debug APK
adb install app/build/outputs/apk/debug/app-debug.apk

# Release APK
adb install app/build/outputs/apk/release/app-release.apk
```

### 5. Run the App
- Click Run in Android Studio or use:
```bash
./gradlew installDebug
```

## Project Structure / Loyiha Tuzilishi

```
PersonalInfoManager/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── kotlin/com/personalinfo/manager/
│   │       │   ├── MainActivity.kt              # Main activity
│   │       │   ├── data/
│   │       │   │   ├── dao/                    # Database access objects
│   │       │   │   ├── database/               # Room database setup
│   │       │   │   ├── model/                  # Data models
│   │       │   │   └── repository/             # Repository pattern
│   │       │   ├── security/
│   │       │   │   └── PinManager.kt           # PIN management & encryption
│   │       │   ├── ui/
│   │       │   │   ├── screen/
│   │       │   │   │   ├── PinScreen.kt        # Login screen
│   │       │   │   │   ├── MainScreen.kt       # Person list
│   │       │   │   │   ├── PersonProfileScreen.kt  # Profile view
│   │       │   │   │   └── AddEditPersonScreen.kt  # Add/edit form
│   │       │   │   ├── theme/                  # Material3 theming
│   │       │   │   └── viewmodel/              # ViewModels
│   │       │   └── utils/
│   │       │       └── ImageUtils.kt           # Image handling
│   │       ├── res/
│   │       │   ├── values/
│   │       │   │   ├── strings.xml
│   │       │   │   ├── colors.xml
│   │       │   │   └── themes.xml
│   │       │   └── xml/
│   │       │       └── file_paths.xml
│   │       └── AndroidManifest.xml
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── build.gradle.kts
└── settings.gradle.kts
```

## Architecture / Arxitektura

The app follows **MVVM (Model-View-ViewModel)** pattern:

- **Model Layer**: Room database with encrypted storage
- **ViewModel Layer**: Manages UI state and business logic
- **View Layer**: Compose-based UI components

### Data Flow
```
UI (Composable)
    ↓
ViewModel (State Management)
    ↓
Repository (Data Access)
    ↓
Room Database + Encrypted Preferences
```

## Security Features / Xavfsizlik Xususiyatlari

1. **PIN Protection**: Secure SHA-256 hashing with salt
2. **Encrypted Storage**: Uses EncryptedSharedPreferences for PIN storage
3. **Database Security**: Room database local storage only
4. **Image Security**: Photos stored in app's private files directory
5. **No Network**: All data stays on device - no cloud sync
6. **Memory Safety**: Kotlin memory-safe language

## Usage Guide / Foydalanish Qo'llanmasi

### First Launch / Birinchi Ishga Tushirish
1. App opens with PIN creation screen
2. Enter 4+ digit PIN
3. Confirm PIN
4. App unlocks with full access

### Main Screen / Asosiy Ekran
- **Search Bar**: Search persons by first name or last name
- **+ Ma'lumot qo'shish**: Add new person
- **Person Cards**: Tap to view profile

### Adding Person / Shaxs Qo'shish
1. Tap "+ Ma'lumot qo'shish" button
2. Fill in:
   - Ism (First Name)
   - Familiya (Last Name)
   - Rasm (Photo) - optional
   - Avtomobil raqami (Car Number) - optional
   - Manzil (Address)
3. Add custom fields if needed:
   - Tap "+ Qo'shimcha ma'lumot"
   - Enter field name and value
   - Tap "+ Yana qo'shish" to add more
4. Tap "Saqlash" (Save)

### Viewing Profile / Profilni Ko'rish
1. Tap person card on main screen
2. View all information
3. Options available:
   - **Tahrirlash** (Edit): Modify all fields
   - **O'chirish** (Delete): Remove person (confirmation required)

### Changing PIN / PIN-ni O'zgartirish
1. From login screen, tap "PIN-ni o'zgartirish"
2. Enter old PIN
3. Enter new PIN (4+ digits)
4. Confirm new PIN
5. Tap "Saqlash"

## Database Schema / Ma'lumotlar Bazasi Sxemasi

### persons table
```sql
CREATE TABLE persons (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    firstName TEXT NOT NULL,
    lastName TEXT NOT NULL,
    photoPath TEXT,
    carNumber TEXT,
    address TEXT NOT NULL,
    registrationDate LONG NOT NULL,
    customFieldsJson TEXT DEFAULT '{}'
)
```

## Dependencies / Bog'lanishlar

- **Jetpack Compose**: UI framework
- **Room**: Local database
- **DataStore**: Encrypted preferences
- **Coil**: Image loading
- **Kotlin Coroutines**: Async operations
- **Security Crypto**: Encryption
- **Kotlinx Serialization**: JSON handling

## Performance Optimization / Ishlash Tezligini Takomillash

- Lazy loading of person list
- Image compression (80% quality JPEG)
- Database indexing on frequently queried fields
- Debounced search (300ms)
- Coroutine-based async operations

## Testing / Sinov

```bash
# Run unit tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest

# Generate coverage report
./gradlew testDebugUnitTest --coverage
```

## Building Release APK / Rilis APK Yaratish

### Step 1: Create Signing Key
```bash
keytool -genkey -v -keystore personalinfo.keystore \
  -keyalg RSA -keysize 2048 -validity 36500 -alias personalinfo
```

### Step 2: Add to gradle.properties
```properties
KEYSTORE_PATH=path/to/personalinfo.keystore
KEYSTORE_PASSWORD=your_password
KEY_ALIAS=personalinfo
KEY_PASSWORD=your_key_password
```

### Step 3: Modify app/build.gradle.kts
```kotlin
signingConfigs {
    create("release") {
        storeFile = file(System.getProperty("KEYSTORE_PATH"))
        storePassword = System.getProperty("KEYSTORE_PASSWORD")
        keyAlias = System.getProperty("KEY_ALIAS")
        keyPassword = System.getProperty("KEY_PASSWORD")
    }
}

buildTypes {
    release {
        signingConfig = signingConfigs.getByName("release")
        // ... other config
    }
}
```

### Step 4: Build
```bash
./gradlew bundleRelease
# or for APK
./gradlew assembleRelease
```

Output: `app/build/outputs/bundle/release/app-release.aab`

## Troubleshooting / Muammolarni Hal Qilish

### Gradle sync fails
- Delete `.gradle` folder
- Delete `build` folders
- Click "Sync Now" again

### APK installation fails
- Check Android version compatibility (min API 24)
- Uninstall previous version: `adb uninstall com.personalinfo.manager`
- Clear Android Studio cache

### Photos not showing
- Check if permissions granted: Settings -> Apps -> Personal Info Manager -> Permissions
- Verify app has storage permission

### Database errors
- Clear app data: Settings -> Apps -> Personal Info Manager -> Storage -> Clear

## File Size / Fayl Hajmi

- Debug APK: ~50-70 MB
- Release APK: ~15-25 MB (with minification)

## Compatibility / Muvofiqlik

| Component | Version |
|-----------|---------|
| Min SDK | 24 (Android 7.0) |
| Target SDK | 34 (Android 14) |
| Compile SDK | 34 (Android 14) |
| Java | 17 |
| Kotlin | 1.9.0+ |

## License / Litsenziya

This project is provided as-is for personal use.

## Contributing / Hissa Qo'shish

Feel free to submit issues and pull requests.

## Support / Qo'llab-Quvvatlash

For issues and questions, please open an issue in the repository.

---

**Developed by**: Claude AI Assistant  
**Date**: 2024  
**Language**: Uzbek/English
