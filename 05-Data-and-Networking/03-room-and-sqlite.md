# Room and SQLite

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 4 file 07 (offline-first)

## Why it matters

Room is the backbone of offline-first apps: it's the single source of truth that the UI observes.
Most Room problems are really **SQLite problems**:
- missing indexes (slow screens),
- main-thread queries,
- broken migrations (crash on update, or **data loss for every user**),
- Flow queries re-emitting too often.

Understanding SQLite under Room is what separates "it works on my phone" from "it works for
100,000 users after six schema changes".

---

## 1. SQLite basics for mobile

- SQLite is an **embedded database**: a single file in `/data/data/<pkg>/databases/`. No server,
  and it's in every Android device.
- **Types are flexible** (type affinity): INTEGER, REAL, TEXT, BLOB, NULL. There are no native
  date or boolean types. Room maps `Boolean` → INTEGER 0/1, and you store dates as epoch millis
  (INTEGER) or ISO strings (TEXT).
- **Transactions:** every write is a transaction. Batching 1,000 inserts in **one** transaction is
  100× faster than 1,000 autocommits (each autocommit syncs to disk).
- **WAL (Write-Ahead Logging):** Room enables it by default (`JournalMode.AUTOMATIC`). Readers
  don't block writers and vice versa, which makes concurrency much better than the rollback
  journal. You'll see `-wal` and `-shm` files next to the DB.

### Indexes

```sql
-- Without an index: full table scan of 50,000 appointments for every query
SELECT * FROM appointments WHERE doctor_id = ? AND start_at >= ? ORDER BY start_at;

CREATE INDEX index_appointments_doctor_start ON appointments(doctor_id, start_at);
```

- A **composite index** `(doctor_id, start_at)` serves `WHERE doctor_id = ?` and
  `WHERE doctor_id = ? AND start_at > ?` and the `ORDER BY start_at`. Column order matters: it
  doesn't help `WHERE start_at > ?` alone (the leftmost-prefix rule).
- Indexes speed up reads and **slow down writes** and use space. Index the columns used in
  `WHERE`, `JOIN` and `ORDER BY` of frequent queries.
- Foreign key columns should be indexed (Room warns you).

### EXPLAIN QUERY PLAN

```sql
EXPLAIN QUERY PLAN SELECT * FROM appointments WHERE doctor_id = 'd1' ORDER BY start_at;
-- Bad:  SCAN appointments  +  USE TEMP B-TREE FOR ORDER BY
-- Good: SEARCH appointments USING INDEX index_appointments_doctor_start (doctor_id=?)
```

Run it in Android Studio's **App Inspection → Database Inspector** (live queries on the running
app) or with `sqlite3` on a pulled DB file.

---

## 2. Room building blocks

```kotlin
@Entity(
    tableName = "appointments",
    foreignKeys = [ForeignKey(entity = DoctorEntity::class, parentColumns = ["id"], childColumns = ["doctor_id"],
        onDelete = ForeignKey.CASCADE)],
    indices = [Index("doctor_id", "start_at"), Index("status")],
)
data class AppointmentEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "doctor_id") val doctorId: String,
    @ColumnInfo(name = "start_at") val startAt: Long,          // epoch millis UTC
    val status: String,
    @ColumnInfo(name = "sync_state", defaultValue = "SYNCED") val syncState: SyncState = SyncState.SYNCED,
    @Embedded(prefix = "loc_") val location: LocationEmbedded?, // columns loc_lat, loc_lng in the same table
)

@Dao
interface AppointmentDao {
    @Query("SELECT * FROM appointments WHERE start_at >= :from ORDER BY start_at")
    fun observeUpcoming(from: Long): Flow<List<AppointmentEntity>>       // Flow: no suspend, re-emits on change

    @Query("SELECT * FROM appointments WHERE id = :id")
    suspend fun byId(id: String): AppointmentEntity?

    @Upsert suspend fun upsertAll(items: List<AppointmentEntity>)       // insert or update (Room 2.5+)

    @Query("DELETE FROM appointments WHERE id IN (:ids)")
    suspend fun deleteByIds(ids: List<String>)

    @Transaction
    suspend fun replaceUpcoming(from: Long, items: List<AppointmentEntity>) {
        deleteFrom(from); upsertAll(items)                               // atomic: observers see one change
    }
    @Query("DELETE FROM appointments WHERE start_at >= :from") suspend fun deleteFrom(from: Long)
}

@Database(entities = [AppointmentEntity::class, DoctorEntity::class], version = 3,
    autoMigrations = [AutoMigration(from = 2, to = 3)], exportSchema = true)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() { abstract fun appointmentDao(): AppointmentDao }
```

- Room **validates SQL at compile time** (wrong column names fail the build). That's a big reason
  to use it over raw SQLite.
- Use **KSP** for the Room compiler.
- **Threading:** `suspend` DAO functions run on Room's executors. `Flow` queries run off the main
  thread. Room throws if you run a blocking query on the main thread (unless you
  `allowMainThreadQueries()`, which you shouldn't).
- **`@Upsert`** vs `@Insert(onConflict = REPLACE)`: REPLACE **deletes then inserts**, which
  triggers `ON DELETE CASCADE` on children and changes rowid. `@Upsert` does a real update. Prefer
  `@Upsert`.

### Type converters

```kotlin
class Converters {
    @TypeConverter fun instantToLong(i: Instant?): Long? = i?.toEpochMilli()
    @TypeConverter fun longToInstant(l: Long?): Instant? = l?.let(Instant::ofEpochMilli)
    @TypeConverter fun syncStateToString(s: SyncState) = s.name
    @TypeConverter fun stringToSyncState(s: String) = SyncState.valueOf(s)
}
```

Avoid converting lists to JSON strings in a column. That makes them impossible to query or index.
Use a related table instead (unless it's truly an opaque blob).

---

## 3. Relations

### One-to-many

```kotlin
data class DoctorWithAppointments(
    @Embedded val doctor: DoctorEntity,
    @Relation(parentColumn = "id", entityColumn = "doctor_id")
    val appointments: List<AppointmentEntity>,
)

@Transaction                                   // Room runs 2 queries: make them consistent
@Query("SELECT * FROM doctors WHERE id = :id")
fun observeDoctorWithAppointments(id: String): Flow<DoctorWithAppointments?>
```

### Many-to-many (doctors ↔ clinics)

```kotlin
@Entity(primaryKeys = ["doctor_id", "clinic_id"], indices = [Index("clinic_id")])
data class DoctorClinicCrossRef(@ColumnInfo(name = "doctor_id") val doctorId: String,
                                @ColumnInfo(name = "clinic_id") val clinicId: String)

data class ClinicWithDoctors(
    @Embedded val clinic: ClinicEntity,
    @Relation(parentColumn = "id", entityColumn = "id",
        associateBy = Junction(DoctorClinicCrossRef::class, parentColumn = "clinic_id", entityColumn = "doctor_id"))
    val doctors: List<DoctorEntity>,
)
```

### Or just write the JOIN
`@Relation` loads **all** children (no filtering or limit). For "next 3 appointments per doctor"
or aggregated data, write a JOIN query into a custom data class, or use a **multimap** return type
(Room 2.4+):

```kotlin
@Query("SELECT * FROM doctors JOIN appointments ON doctors.id = appointments.doctor_id WHERE start_at > :now")
fun upcomingByDoctor(now: Long): Flow<Map<DoctorEntity, List<AppointmentEntity>>>
```

---

## 4. Flow queries and invalidation

Room's **InvalidationTracker** uses SQLite triggers to know when a **table** changes. Every Flow
query touching that table **re-runs** and emits.

Consequences:
- **Table-level granularity:** updating appointment A re-runs the query observing appointment B
  (same table). Add **`.distinctUntilChanged()`** to avoid redundant UI updates.
- A big transaction triggers **one** invalidation at commit, so batch writes in transactions.
- Queries on large tables re-run on every write. Keep observed queries indexed and limited.
- `@Transaction` on Flow relation queries makes the multi-query read consistent.

```kotlin
fun observeAppointment(id: String): Flow<Appointment?> =
    dao.observeById(id).distinctUntilChanged().map { it?.toDomain() }
```

---

## 5. Migrations: the scariest part

When you change the schema, bump `version` and provide a migration. Otherwise Room throws on
startup (or, with `fallbackToDestructiveMigration()`, **deletes all user data**).

### Export schemas (required for auto-migrations and testing)

```kotlin
// build.gradle.kts (Room Gradle plugin)
room { schemaDirectory("$projectDir/schemas") }   // commit these JSON files to git!
```

### Auto-migrations (Room 2.4+)

For simple changes (add a column with a default, add a table), Room generates the SQL:

```kotlin
@Database(version = 3, autoMigrations = [
    AutoMigration(from = 1, to = 2),
    AutoMigration(from = 2, to = 3, spec = Migration2to3::class),
])

@RenameColumn(tableName = "appointments", fromColumnName = "date", toColumnName = "start_at")
class Migration2to3 : AutoMigrationSpec
```

Specs handle ambiguous changes: `@RenameColumn`, `@RenameTable`, `@DeleteColumn`, `@DeleteTable`.

### Manual migrations (complex changes)

Example: splitting `full_name` into `first_name` + `last_name`. SQLite's `ALTER TABLE` is limited,
so the standard approach is **create new → copy → drop → rename**:

```kotlin
val MIGRATION_3_4 = object : Migration(3, 4) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("""CREATE TABLE patients_new (
            id TEXT NOT NULL PRIMARY KEY, first_name TEXT NOT NULL, last_name TEXT NOT NULL, phone TEXT)""")
        db.execSQL("""INSERT INTO patients_new (id, first_name, last_name, phone)
            SELECT id,
                   CASE WHEN instr(full_name, ' ') > 0 THEN substr(full_name, 1, instr(full_name, ' ') - 1) ELSE full_name END,
                   CASE WHEN instr(full_name, ' ') > 0 THEN substr(full_name, instr(full_name, ' ') + 1) ELSE '' END,
                   phone
            FROM patients""")
        db.execSQL("DROP TABLE patients")
        db.execSQL("ALTER TABLE patients_new RENAME TO patients")
        db.execSQL("CREATE INDEX IF NOT EXISTS index_patients_last_name ON patients(last_name)")
    }
}
Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db").addMigrations(MIGRATION_3_4).build()
```

The schema after migration must **exactly** match what Room expects (columns, types, nullability,
defaults, indexes). Copy the SQL from the exported schema JSON to be safe.

### Test every migration

```kotlin
@RunWith(AndroidJUnit4::class)
class MigrationTest {
    @get:Rule val helper = MigrationTestHelper(InstrumentationRegistry.getInstrumentation(), AppDatabase::class.java)

    @Test fun migrate3To4_splitsNames() {
        helper.createDatabase("test.db", 3).use { db ->
            db.execSQL("INSERT INTO patients (id, full_name, phone) VALUES ('p1', 'Sara Ali Hassan', NULL)")
        }
        val db = helper.runMigrationsAndValidate("test.db", 4, true, MIGRATION_3_4)   // validates schema too
        db.query("SELECT first_name, last_name FROM patients WHERE id = 'p1'").use { c ->
            c.moveToFirst()
            assertEquals("Sara", c.getString(0)); assertEquals("Ali Hassan", c.getString(1))
        }
    }

    @Test fun migrateAll() {                                 // from version 1 all the way to latest
        helper.createDatabase("all.db", 1).close()
        Room.databaseBuilder(ApplicationProvider.getApplicationContext(), AppDatabase::class.java, "all.db")
            .addMigrations(*ALL_MIGRATIONS).build().apply { openHelper.writableDatabase.close() }
    }
}
```

Rules:
- Never edit a released migration.
- Test upgrades from **every** released version (users skip versions).
- `fallbackToDestructiveMigration()` only for pure caches you can re-download, never for user data
  or the outbox.

---

## 6. Full-text search (FTS)

`LIKE '%cardio%'` can't use an index and gets slow. FTS creates an inverted index:

```kotlin
@Fts4(contentEntity = DoctorEntity::class)              // external content: no duplicated data
@Entity(tableName = "doctors_fts")
data class DoctorFts(val name: String, val specialty: String)

@Query("""SELECT doctors.* FROM doctors JOIN doctors_fts ON doctors.rowid = doctors_fts.rowid
          WHERE doctors_fts MATCH :query""")
fun search(query: String): Flow<List<DoctorEntity>>      // query = "cardio*" for prefix match
```

- Arabic: FTS4's default tokenizer splits on whitespace. It doesn't normalize Arabic letter forms
  (أ/ا/إ, ة/ه) or diacritics. Normalize text before storing **and** querying (store a normalized
  `search_text` column).
- Sanitize user input for MATCH syntax (quotes, operators).

---

## 7. Room in KMP and other options

- **Room 2.7+ supports Kotlin Multiplatform** (Android, iOS, JVM desktop) with the bundled SQLite
  driver (`BundledSQLiteDriver`). DAOs must be `suspend`/Flow, and there's no `LiveData`.
- **SQLDelight:** write SQL files and generate type-safe Kotlin APIs. KMP from the start. Loved by
  developers who prefer SQL-first.
- **Realm / ObjectBox:** object databases. Realm Kotlin (MongoDB) was deprecated for Device Sync
  in 2024. Be careful choosing it for new projects.
- **SQLCipher:** an encrypted SQLite. Works with Room through `SupportOpenHelperFactory`
  (Phase 8).

---

## 8. Testing Room

```kotlin
@Before fun setUp() {
    db = Room.inMemoryDatabaseBuilder(ApplicationProvider.getApplicationContext(), AppDatabase::class.java)
        .allowMainThreadQueries()     // OK in tests only
        .build()
    dao = db.appointmentDao()
}

@Test fun observeUpcoming_emitsOnInsert() = runTest {
    dao.observeUpcoming(from = 0).test {
        assertEquals(emptyList(), awaitItem())
        dao.upsertAll(listOf(sample))
        assertEquals(listOf(sample), awaitItem())
    }
}
```

Run DAO tests with **Robolectric** (JVM, fast) or as instrumented tests (real device SQLite).
Robolectric uses a real SQLite build too (native or the bundled driver in newer versions).

---

## Pitfalls

1. Missing indexes on filtered, joined or sorted columns.
2. Inserting items one by one outside a transaction.
3. `REPLACE` conflict strategy unexpectedly cascading deletes.
4. `fallbackToDestructiveMigration()` on user data.
5. Not exporting schemas, or not testing migrations from every version.
6. Lists stored as JSON strings in columns.
7. Flow queries without `distinctUntilChanged()` causing UI churn.
8. `@Relation` used where a filtered JOIN is needed.
9. Dates stored as local-time strings.
10. `LIKE '%x%'` search on big tables.

---

## Interview questions

1. Why are transactions important for SQLite write performance?
2. What does WAL mode change?
3. How do composite indexes work? What's the leftmost-prefix rule?
4. How does Room know when to re-emit a Flow query?
5. `@Upsert` vs `OnConflictStrategy.REPLACE`?
6. How do you write and test a migration? What are auto-migrations?
7. How do you model many-to-many relations in Room?
8. How would you implement fast search over doctors, including Arabic names?
9. Room vs SQLDelight for KMP?

---

## Exercises

1. **Model the domain.** Create Room entities for doctors, clinics, patients and appointments,
   with relations, foreign keys and indexes. Write DAO tests.
2. **Migration.** Write and test the `full_name` split migration above, plus `migrateAll` from
   version 1.
3. **Query plan.** Insert 50,000 fake appointments, find a slow query with `EXPLAIN QUERY PLAN`,
   add the right index, and measure before and after.
4. **FTS + Arabic.** Implement doctor search with FTS4 and Arabic normalization. Test "احمد" vs
   "أحمد".
5. **Database Inspector.** Explore the patient app's DB live and write down every table and its
   purpose.

---

## Resources (with what you'll learn there)

### Official documentation
- **Save data in a local database using Room**: https://developer.android.com/training/data-storage/room
  - Setup, entities, DAOs, the database class, and KSP configuration.
- **Define relationships between objects**: https://developer.android.com/training/data-storage/room/relationships
  - One-to-one, one-to-many, many-to-many (Junction), nested relations, and multimap queries.
- **Write asynchronous DAO queries**: https://developer.android.com/training/data-storage/room/async-queries
  - Suspend functions, Flow and observable queries, and the threading model.
- **Migrate your Room database**: https://developer.android.com/training/data-storage/room/migrating-db-versions
  - Auto-migrations, specs, manual migrations, testing with `MigrationTestHelper`, and handling
    missing paths.
- **Room KMP setup**: https://developer.android.com/kotlin/multiplatform/room
  - Using Room in shared code with the bundled SQLite driver.
- **Database Inspector**: https://developer.android.com/studio/inspect/database
  - Live queries, editing data, and offline snapshots.
- **SQLite documentation: Query planning**: https://www.sqlite.org/queryplanner.html
  - How SQLite uses indexes, covering indexes, and how ORDER BY uses indexes. **A must read.**
- **SQLite: EXPLAIN QUERY PLAN**: https://www.sqlite.org/eqp.html
  - How to read the output (SCAN vs SEARCH, temp B-trees).
- **SQLite: WAL**: https://www.sqlite.org/wal.html
  - How write-ahead logging works, checkpoints, and concurrency.
- **SQLite FTS3/FTS4**: https://www.sqlite.org/fts3.html
  - Full-text query syntax, tokenizers, external content tables.
- **SQLDelight**: https://sqldelight.github.io/sqldelight/
  - SQL-first, type-safe database code for KMP.

### Articles and talks (search by exact title)
- **"7 Pro-tips for Room"**, Florina Muntenescu, *Android Developers* (Medium)
  - Pre-populating, `@Transaction`, DAO inheritance, selecting only needed columns, and avoiding
    false Flow emissions with `distinctUntilChanged`.
- **"Understanding migrations with Room"** and **"Testing Room migrations"**, Florina Muntenescu
  (Medium)
  - Migration scenarios step by step: what happens with no migration, destructive fallback, and
    testing.
- **"Use the index, Luke!"**, Markus Winand: https://use-the-index-luke.com/
  - A free, excellent guide to SQL indexing (B-trees, composite indexes, ORDER BY). Applies
    directly to SQLite.
- **"Room auto-migrations"**, Android Developers (Medium)
  - Auto-migration specs with rename and delete examples.
- **"SQLite is not a toy database"**, Anton Zhiyanov (antonz.org)
  - Advanced SQLite features (JSON functions, window functions, CTEs) you can use in Room
    `@Query`s.

---

## Checklist

- [ ] I can read EXPLAIN QUERY PLAN and design composite indexes
- [ ] I modeled a domain with relations and tests
- [ ] I wrote and tested a complex manual migration
- [ ] I implemented FTS search with Arabic normalization
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
