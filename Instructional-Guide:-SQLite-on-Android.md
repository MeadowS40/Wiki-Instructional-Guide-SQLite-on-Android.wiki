# Wiki Instructional: SQLite Basics for Android

## Wireframes
**What:** Low-fidelity sketches created before coding.  
**Role:** UI defines data. Every input field in your wireframe represents a specific column needed in your database.  
**Best Practice:** Finalize wireframes first to avoid database restructuring later.

## Local Storage
**SQLite:** An embedded database for offline functionality. Stores structured data like contact lists or messages.  
**SQLiteOpenHelper:** A helper class that manages database creation and version upgrades. Override `onCreate()` and `onUpgrade()`.  
**Contract Class:** A container of constants that defines your table and column names. Acts as a single source of truth.

## Basic Operations (CRUD)

| Operation | Method | Key Object |
| :--- | :--- | :--- |
| Create (Insert) | `insert()` | `ContentValues` |
| Read (Query) | `query()` | `Cursor` |
| Update | `update()` | `ContentValues` |
| Delete | `delete()` | `selection` + `selectionArgs` |

**Important:** Always use `selectionArgs` to prevent SQL injection.

## Cloud Integration
**GCP Credits:** Use them to sync local SQLite data with Cloud Firestore.  
**Hybrid Strategy:** Use SQLite for speed/offline access and Google Cloud for real-time backups and multi-device syncing.

## Database Forensics
**The Link:** SQLite `.db` files are primary targets for forensic investigators to recover deleted logs and user history.  
**Security:** Developers must use encryption (e.g., SQLCipher) to protect local data from unauthorized forensic access.

## Quick Tips
Call getWritableDatabase() on a background thread

Close Cursor and Database when done to avoid memory leaks

Increment DATABASE_VERSION whenever you change your table structure

## Simple Code Template

```kotlin
// 1. Define Contract (like a blueprint)
object FeedContract {
    object FeedEntry {
        const val TABLE_NAME = "feeds"
        const val COLUMN_TITLE = "title"
    }
}

// 2. Create Helper (builds the database)
class FeedDbHelper(context: Context) : SQLiteOpenHelper(context, "Feed.db", null, 1) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("CREATE TABLE ${FeedContract.FeedEntry.TABLE_NAME} (${FeedContract.FeedEntry.COLUMN_TITLE} TEXT)")
    }
    override fun onUpgrade(db: SQLiteDatabase, old: Int, new: Int) {
        db.execSQL("DROP TABLE IF EXISTS ${FeedContract.FeedEntry.TABLE_NAME}")
        onCreate(db)
    }
}

// 3. Insert Data
val db = dbHelper.writableDatabase
val values = ContentValues().apply { put(FeedContract.FeedEntry.COLUMN_TITLE, "Hello") }
val newRowId = db.insert(FeedContract.FeedEntry.TABLE_NAME, null, values)

// 4. Read Data
val cursor = db.query(FeedContract.FeedEntry.TABLE_NAME, null, null, null, null, null, null)