# Wiki Instructional Guide: SQLite on Android

## Overview

SQLite is Android's built-in database for structured or repeating data (like contacts). This guide covers schema design, CRUD operations, and how SQLite connects to wireframing, cloud integration, and database forensics.

---

## Part 1: Wireframes – Planning Your Database Before Coding

**What:** Low-fidelity sketches created before coding.

**Role:** UI defines the database. Every input field in your wireframe represents a specific column needed in your database.

**Best Practice:** Finalize wireframes first to avoid costly database restructuring later.

**Example Wireframe to Database Mapping:**

| Wireframe Element | Database Column |
|------------------|-----------------|
| "Title" input field | `title TEXT` |
| "Subtitle" input field | `subtitle TEXT` |
| "Date" picker | `entry_date INTEGER` |

---

## Part 2: Define Your Schema with a Contract Class

A contract class organizes table and column names as constants for reuse across your app.

```kotlin
object FeedReaderContract {
    object FeedEntry : BaseColumns {
        const val TABLE_NAME = "entry"
        const val COLUMN_NAME_TITLE = "title"
        const val COLUMN_NAME_SUBTITLE = "subtitle"
    }
}

---

## Part 3: Local Storage with SQLite

SQLite: An embedded database for offline functionality. Android stores it in your app's private folder.

Create Database with SQLiteOpenHelper

class FeedReaderDbHelper(context: Context) : SQLiteOpenHelper(
    context, DATABASE_NAME, null, DATABASE_VERSION) {
    
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(SQL_CREATE_ENTRIES)
    }
    
    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL(SQL_DELETE_ENTRIES)
        onCreate(db)
    }
    
    companion object {
        const val DATABASE_VERSION = 1
        const val DATABASE_NAME = "FeedReader.db"
    }
}

private const val SQL_CREATE_ENTRIES =
    "CREATE TABLE ${FeedEntry.TABLE_NAME} (" +
            "${BaseColumns._ID} INTEGER PRIMARY KEY," +
            "${FeedEntry.COLUMN_NAME_TITLE} TEXT," +
            "${FeedEntry.COLUMN_NAME_SUBTITLE} TEXT)"

private const val SQL_DELETE_ENTRIES = "DROP TABLE IF EXISTS ${FeedEntry.TABLE_NAME}"

---

## Part 4: CRUD Operations

Create (Insert)

val db = dbHelper.writableDatabase
val values = ContentValues().apply {
    put(FeedEntry.COLUMN_NAME_TITLE, "My Title")
    put(FeedEntry.COLUMN_NAME_SUBTITLE, "My Subtitle")
}
val newRowId = db.insert(FeedEntry.TABLE_NAME, null, values)

Read (Query)

val db = dbHelper.readableDatabase
val projection = arrayOf(BaseColumns._ID, FeedEntry.COLUMN_NAME_TITLE)
val selection = "${FeedEntry.COLUMN_NAME_TITLE} = ?"
val selectionArgs = arrayOf("My Title")

val cursor = db.query(FeedEntry.TABLE_NAME, projection, selection, selectionArgs, null, null, null)

with(cursor) {
    while (moveToNext()) {
        val title = getString(getColumnIndexOrThrow(FeedEntry.COLUMN_NAME_TITLE))
    }
}
cursor.close()

Update

val db = dbHelper.writableDatabase
val values = ContentValues().apply {
    put(FeedEntry.COLUMN_NAME_TITLE, "New Title")
}
val selection = "${FeedEntry.COLUMN_NAME_TITLE} LIKE ?"
val selectionArgs = arrayOf("Old Title")
val count = db.update(FeedEntry.TABLE_NAME, values, selection, selectionArgs)

Delete

val db = dbHelper.writableDatabase
val selection = "${FeedEntry.COLUMN_NAME_TITLE} LIKE ?"
val selectionArgs = arrayOf("Title to Delete")
val deletedRows = db.delete(FeedEntry.TABLE_NAME, selection, selectionArgs)

Security: Using ? placeholders prevents SQL injection

---

## Part 5: Manage Database Connection

override fun onDestroy() {
    dbHelper.close()
    super.onDestroy()
}

---

## Part 6: Cloud Integration with GCP Credits

GCP Credits: Sync local SQLite with Cloud Firestore.

Hybrid Strategy: SQLite for offline speed + Google Cloud for backups and multi-device sync.

GCP Service: Cloud Firestore, Cloud Storage, Cloud SQL.

Use: Multi-device sync, Backup .db files, Migrate to production.

dbHelper.close()
val dbFile = context.getDatabasePath("FeedReader.db")
// Upload to GCP Cloud Storage

---

## Part 7: Database Forensics – Security

The Link: SQLite .db files are primary targets for forensic investigators to recover deleted data.

Security: Encrypt local data with SQLCipher.

Risk: Deleted data recovery (SQLite doesn't immediately erase), and File Access (Extractable from rooted devices).

// Add: implementation "net.zetetic:android-database-sqlcipher:4.5.0"
val db = SQLiteDatabase.openOrCreateDatabase(databaseFile, "password", null)

---

## Part 8: Room – Recommended Alternative

Room: Official Jetpack library for safe SQLite management.

Benefits: Compile-time SQL verification, less boilerplate, LiveData support.

Use Room for production apps. Use raw SQLite for learning.

| Concept | Summary |
|---------|---------|
| Wireframes | Every input = one database column |
| SQLite | Embedded local database |
| Room | Jetpack wrapper for SQLite |
| GCP Credits | Sync local to cloud |
| Forensics | Encrypt with SQLCipher |
| Security | Use `?` placeholders |
