# Technical Documentation - Texnik Hujjatlar

## Table of Contents

1. [Architecture](#architecture)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Data Models](#data-models)
5. [API Reference](#api-reference)
6. [Security Implementation](#security-implementation)
7. [Database Schema](#database-schema)
8. [Lifecycle](#lifecycle)

---

## Architecture

### MVVM Pattern

The application follows the Model-View-ViewModel (MVVM) architectural pattern:

```
┌─────────────────────────────────────────────────┐
│              Compose UI (View)                   │
│  - PinScreen                                     │
│  - MainScreen                                    │
│  - PersonProfileScreen                          │
│  - AddEditPersonScreen                          │
└────────────┬────────────────────────────────────┘
             │ (StateFlow)
             ↓
┌─────────────────────────────────────────────────┐
│           ViewModels (ViewModel)                 │
│  - AuthViewModel (Authentication)               │
│  - PersonViewModel (Data Management)            │
└────────────┬────────────────────────────────────┘
             │ (Repository Pattern)
             ↓
┌─────────────────────────────────────────────────┐
│          Repository (Business Logic)            │
│  - PersonRepository                             │
└────────────┬────────────────────────────────────┘
             │
             ↓
┌─────────────────────────────────────────────────┐
│     Data Layer (Database & Storage)             │
│  - Room Database (persons table)                │
│  - EncryptedSharedPreferences (PIN)             │
│  - File System (Photos)                         │
└─────────────────────────────────────────────────┘
```

### Data Flow

1. **User Interaction** → UI Composables
2. **Event Dispatch** → ViewModel methods
3. **State Update** → StateFlow emission
4. **Repository Call** → Async coroutine execution
5. **Database Operation** → Room persistence
6. **UI Recomposition** → Automatic via collectAsState()

---

## Project Structure

```
PersonalInfoManager/
│
├── app/
│   ├── src/main/
│   │   ├── kotlin/com/personalinfo/manager/
│   │   │   ├── MainActivity.kt                    # Entry point
│   │   │   │
│   │   │   ├── data/                             # Data layer
│   │   │   │   ├── dao/
│   │   │   │   │   └── PersonDao.kt              # Database queries
│   │   │   │   ├── database/
│   │   │   │   │   └── PersonDatabase.kt         # Room database setup
│   │   │   │   ├── model/
│   │   │   │   │   └── Person.kt                 # Data classes
│   │   │   │   └── repository/
│   │   │   │       └── PersonRepository.kt       # Business logic
│   │   │   │
│   │   │   ├── security/                         # Security layer
│   │   │   │   └── PinManager.kt                 # PIN encryption
│   │   │   │
│   │   │   ├── ui/                               # Presentation layer
│   │   │   │   ├── screen/
│   │   │   │   │   ├── PinScreen.kt              # Login UI
│   │   │   │   │   ├── MainScreen.kt             # List view
│   │   │   │   │   ├── PersonProfileScreen.kt    # Profile view
│   │   │   │   │   └── AddEditPersonScreen.kt    # Form view
│   │   │   │   ├── theme/
│   │   │   │   │   ├── Color.kt                  # Color scheme
│   │   │   │   │   └── Type.kt                   # Typography
│   │   │   │   └── viewmodel/
│   │   │   │       ├── AuthViewModel.kt          # Auth state
│   │   │   │       └── PersonViewModel.kt        # Person state
│   │   │   │
│   │   │   └── utils/
│   │   │       └── ImageUtils.kt                 # Image handling
│   │   │
│   │   └── res/
│   │       ├── values/
│   │       │   ├── strings.xml                   # Text resources
│   │       │   ├── colors.xml                    # Colors
│   │       │   └── themes.xml                    # Theme config
│   │       └── xml/
│   │           ├── file_paths.xml                # FileProvider config
│   │           ├── data_extraction_rules.xml     # Backup rules
│   │           └── backup_descriptor.xml         # Backup config
│   │
│   ├── build.gradle.kts                          # Dependencies
│   └── proguard-rules.pro                        # Code obfuscation
│
├── build.gradle.kts                              # Root config
├── settings.gradle.kts                           # Project settings
├── gradle.properties                             # Gradle config
├── README.md                                     # Documentation
├── QUICK_START.md                                # Quick setup
├── TECHNICAL.md                                  # This file
├── build.sh                                      # Unix build script
└── build.bat                                     # Windows build script
```

---

## Core Components

### 1. MainActivity

Entry point of the application. Handles:
- Compose UI setup
- ViewModel initialization
- Navigation state management
- Screen transitions

```kotlin
class MainActivity : ComponentActivity() {
    // Initializes auth and person viewmodels
    // Manages screen state ("main", "profile", "add_edit")
    // Handles delete confirmation dialog
}
```

### 2. PinManager (Security)

Handles PIN security with encryption:
- SHA-256 hashing with salt
- EncryptedSharedPreferences storage
- Secure random salt generation

```kotlin
class PinManager(context: Context) {
    fun setPin(pin: String): Boolean           // Create initial PIN
    fun verifyPin(pin: String): Boolean        // Check PIN
    fun changePin(oldPin: String, newPin: String): Boolean  // Update PIN
}
```

### 3. AuthViewModel

Manages authentication state:
- PIN setup vs login mode
- PIN input validation
- Error messages
- PIN change dialog

```kotlin
class AuthViewModel : ViewModel {
    val uiState: StateFlow<AuthUiState>
    fun verifyPin()
    fun changePin()
}
```

### 4. PersonViewModel

Manages person data state:
- Person list loading
- Search functionality
- CRUD operations
- Selection management

```kotlin
class PersonViewModel : ViewModel {
    val uiState: StateFlow<PersonUiState>
    fun addPerson(...)
    fun updatePerson(...)
    fun deletePerson(personId: Long)
    fun selectPerson(person: PersonWithCustomFields)
    fun onSearchQueryChanged(query: String)
}
```

### 5. PersonRepository

Business logic layer:
- Person CRUD operations
- Custom field serialization/deserialization
- Search filtering

```kotlin
class PersonRepository(private val personDao: PersonDao) {
    fun getAllPersons(): Flow<List<PersonWithCustomFields>>
    fun searchPersons(query: String): Flow<List<PersonWithCustomFields>>
    suspend fun insertPerson(...)
    suspend fun updatePerson(...)
    suspend fun deletePerson(person: Person)
}
```

---

## Data Models

### Person Entity

```kotlin
@Entity(tableName = "persons")
data class Person(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val firstName: String,
    val lastName: String,
    val photoPath: String?,
    val carNumber: String?,
    val address: String,
    val registrationDate: Long = System.currentTimeMillis(),
    val customFieldsJson: String = "{}"  // JSON serialized map
)
```

### PersonWithCustomFields

```kotlin
data class PersonWithCustomFields(
    val person: Person,
    val customFields: Map<String, String> = emptyMap()
)
```

### State Models

#### AuthUiState
```kotlin
data class AuthUiState(
    val isPinSet: Boolean = false,
    val isAuthenticated: Boolean = false,
    val currentPinInput: String = "",
    val pinError: String? = null,
    val isInitialSetup: Boolean = false,
    val showChangePinDialog: Boolean = false,
    val changePinOldPin: String = "",
    val changePinNewPin: String = "",
    val changePinConfirmPin: String = "",
    val changePinError: String? = null
)
```

#### PersonUiState
```kotlin
data class PersonUiState(
    val persons: List<PersonWithCustomFields> = emptyList(),
    val searchQuery: String = "",
    val selectedPerson: PersonWithCustomFields? = null,
    val isLoading: Boolean = false,
    val error: String? = null
)
```

---

## API Reference

### PersonDao

```kotlin
@Dao
interface PersonDao {
    @Insert
    suspend fun insert(person: Person): Long
    
    @Update
    suspend fun update(person: Person)
    
    @Delete
    suspend fun delete(person: Person)
    
    @Query("SELECT * FROM persons WHERE id = :personId")
    suspend fun getPersonById(personId: Long): Person?
    
    @Query("SELECT * FROM persons ORDER BY firstName ASC")
    fun getAllPersons(): Flow<List<Person>>
    
    @Query("SELECT * FROM persons WHERE firstName LIKE :searchQuery OR lastName LIKE :searchQuery")
    fun searchPersons(searchQuery: String): Flow<List<Person>>
    
    @Query("DELETE FROM persons WHERE id = :personId")
    suspend fun deleteById(personId: Long)
}
```

### PersonRepository

```kotlin
class PersonRepository {
    fun getAllPersons(): Flow<List<PersonWithCustomFields>>
    
    fun searchPersons(query: String): Flow<List<PersonWithCustomFields>>
    
    suspend fun getPersonById(personId: Long): PersonWithCustomFields?
    
    suspend fun insertPerson(
        firstName: String,
        lastName: String,
        photoPath: String?,
        carNumber: String?,
        address: String,
        customFields: Map<String, String>
    ): Long
    
    suspend fun updatePerson(
        personId: Long,
        firstName: String,
        lastName: String,
        photoPath: String?,
        carNumber: String?,
        address: String,
        customFields: Map<String, String>,
        currentPerson: Person
    )
    
    suspend fun deletePerson(person: Person)
    
    suspend fun deletePersonById(personId: Long)
}
```

### ImageUtils

```kotlin
object ImageUtils {
    fun saveImageToAppStorage(context: Context, uri: Uri): String?
    
    fun getImageFile(path: String): File?
    
    fun deleteImageFile(path: String): Boolean
    
    fun copyImage(context: Context, sourcePath: String): String?
}
```

---

## Security Implementation

### PIN Security

```
User Input (1234)
    ↓
Add Salt (random 16 bytes)
    ↓
SHA-256 Hash (1234 + salt)
    ↓
Base64 Encode
    ↓
EncryptedSharedPreferences Storage
```

**Encryption Flow:**
1. Generate random 16-byte salt using SecureRandom
2. Concatenate PIN with salt
3. Apply SHA-256 hashing
4. Base64 encode result
5. Store in EncryptedSharedPreferences (uses AES-256-GCM)

**Verification Flow:**
1. Retrieve stored hash and salt
2. Hash input PIN with stored salt
3. Compare with stored hash
4. Return boolean result

### Storage Security

1. **PIN**: EncryptedSharedPreferences with AES-256-GCM
2. **Database**: Room database (local only)
3. **Photos**: App's private files directory (`/data/data/[app]/files/person_images/`)
4. **No Network**: Zero data transmission outside device

---

## Database Schema

### persons Table

| Column | Type | Constraint | Description |
|--------|------|-----------|-------------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | Unique identifier |
| firstName | TEXT | NOT NULL | Person's first name |
| lastName | TEXT | NOT NULL | Person's last name |
| photoPath | TEXT | NULLABLE | Path to photo file |
| carNumber | TEXT | NULLABLE | Vehicle registration |
| address | TEXT | NOT NULL | Physical address |
| registrationDate | LONG | NOT NULL | Registration timestamp |
| customFieldsJson | TEXT | DEFAULT '{}' | JSON custom fields |

### Indexes

```sql
CREATE INDEX idx_firstName ON persons(firstName);
CREATE INDEX idx_lastName ON persons(lastName);
```

### Custom Fields JSON Format

```json
{
  "Telefon raqami": "+998 90 123 45 67",
  "Ish joyi": "ABC Company",
  "Elektron pochta": "person@example.com"
}
```

---

## Lifecycle

### App Initialization

```
1. MainActivity.onCreate()
   ├── setContent {} Composition
   ├── PinManager initialization
   ├── PersonDatabase initialization
   ├── AuthViewModel initialization
   └── PersonViewModel initialization

2. Check PIN status
   ├── If not set → PinScreen for setup
   └── If set → PinScreen for login

3. After authentication
   └── MainScreen with person list
```

### Adding Person

```
1. MainScreen: User clicks "+ Ma'lumot qo'shish"
   ├── currentScreen = "add_edit"
   └── AddEditPersonScreen displayed

2. AddEditPersonScreen
   ├── User fills form
   ├── User selects photo (optional)
   ├── User adds custom fields
   └── User clicks "Saqlash"

3. PersonViewModel.addPerson() called
   ├── Create Person object
   ├── Serialize custom fields to JSON
   ├── Save to database
   └── Emit updated list via Flow

4. UI recomposes
   └── Person appears in MainScreen list
```

### Viewing Profile

```
1. MainScreen: User clicks person card
   ├── personViewModel.selectPerson(person)
   ├── currentScreen = "profile"
   └── PersonProfileScreen displayed

2. PersonProfileScreen
   ├── Show photo
   ├── Show all fields
   ├── Only show carNumber if not empty
   └── Show custom fields
```

### Editing Person

```
1. PersonProfileScreen: User clicks "Tahrirlash"
   ├── editingPerson = person
   ├── currentScreen = "add_edit"
   └── AddEditPersonScreen displayed with data

2. AddEditPersonScreen (edit mode)
   ├── All fields pre-filled
   ├── User modifies fields
   └── User clicks "Saqlash"

3. PersonViewModel.updatePerson() called
   ├── Update database record
   ├── Refresh selected person
   └── Emit updated list
```

### Deleting Person

```
1. PersonProfileScreen: User clicks "O'chirish"
   └── showDeleteConfirmation = true

2. DeleteConfirmationDialog shown
   ├── User confirms or cancels
   
3. If confirmed:
   ├── PersonViewModel.deletePerson()
   ├── Delete from database
   ├── Deselect person
   └── Return to MainScreen
```

---

## Performance Optimizations

### List Performance
- `LazyColumn` for efficient rendering
- Only visible items rendered
- Key parameter for proper recomposition

### Search Performance
- Debounced search (300ms)
- Database-level filtering
- Coroutine-based async operations

### Image Performance
- JPEG compression (80% quality)
- Stored in private directory
- Async loading with Coil

### Database Performance
- Indexes on frequently queried columns
- Flow-based reactive updates
- Coroutine-based queries

---

## Error Handling

### PIN Errors
- Empty PIN
- PIN too short (< 4 digits)
- Incorrect PIN on login
- PIN mismatch on change

### Database Errors
- Try-catch in repository
- StateFlow error emission
- UI error message display

### Image Errors
- Missing image handling
- Invalid URI handling
- Fallback to initials

---

## Testing Guidelines

### Unit Tests
```bash
./gradlew test
```

### Instrumented Tests
```bash
./gradlew connectedAndroidTest
```

### Test Coverage
```bash
./gradlew testDebugUnitTest --coverage
```

---

## Dependencies Summary

| Dependency | Version | Purpose |
|-----------|---------|---------|
| androidx.compose.ui | 1.6.0 | UI Framework |
| androidx.room | 2.6.1 | Local Database |
| androidx.datastore | 1.0.0 | Encrypted Preferences |
| coil-compose | 2.5.0 | Image Loading |
| kotlinx.serialization | 1.6.0 | JSON Serialization |
| androidx.security | 1.1.0-alpha06 | Encryption |

---

## Troubleshooting

### Common Issues

**Database Issues**
- Clear app data in Settings
- Database migrations handled automatically

**Image Issues**
- Check file permissions
- Verify image path exists
- Use fallback initials display

**Compose Issues**
- Clear build cache: `./gradlew clean`
- Invalidate IDE caches

---

Last Updated: 2024
Version: 1.0.0
