# Paging and Large Data Sets

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–04, Phase 3 lazy lists

## Why it matters

Chat histories, appointment archives, notification feeds and doctor directories can have
thousands of items. Loading them all at once:
- wastes bandwidth and battery,
- makes the first screen slow,
- uses lots of memory.

Paging loads **what the user sees, plus a buffer**, as they scroll. Paging 3 is the Jetpack
library for it. Knowing when **not** to use it is just as important.

---

## 1. Paging 3 architecture

```
┌──────────── UI layer ────────────┐   ┌──── ViewModel ────┐   ┌────────── Data layer ──────────┐
│ LazyColumn                        │   │ Pager(config) {   │   │ PagingSource (network or Room) │
│  items(lazyPagingItems) ◄─────────┼── │   pagingSource }  │ ◄─│ RemoteMediator (network → DB)  │
│  loadState → spinner / error      │   │ .flow             │   │                                │
│                                   │   │ .cachedIn(scope)  │   │                                │
└───────────────────────────────────┘   └───────────────────┘   └────────────────────────────────┘
```

| Class | Role |
|---|---|
| `PagingSource<Key, Value>` | loads one page for a key (page number, cursor). One snapshot of data |
| `RemoteMediator` | for network + DB: fetches from network and writes to Room when the DB runs out |
| `Pager` | builds the `Flow<PagingData<T>>` from a config + a source factory |
| `PagingConfig` | `pageSize`, `prefetchDistance`, `initialLoadSize`, `enablePlaceholders`, `maxSize` |
| `PagingData<T>` | a stream of pages for the UI (not a list: you can't access it directly) |
| `LoadState` | `NotLoading` / `Loading` / `Error` for `refresh`, `prepend`, `append` |

---

## 2. Network-only PagingSource

```kotlin
class MessagesPagingSource(
    private val api: ChatApi,
    private val ticketId: String,
) : PagingSource<String, MessageDto>() {          // Key = cursor string

    override suspend fun load(params: LoadParams<String>): LoadResult<String, MessageDto> = try {
        val page = api.messages(ticketId, cursor = params.key, limit = params.loadSize)
        LoadResult.Page(
            data = page.items,
            prevKey = null,                         // only appending (older messages)
            nextKey = page.nextCursor,              // null = end reached
        )
    } catch (e: CancellationException) { throw e }
      catch (e: IOException) { LoadResult.Error(e) }
      catch (e: HttpException) { LoadResult.Error(e) }

    // Where to restart after invalidation (refresh): closest page to the user's position
    override fun getRefreshKey(state: PagingState<String, MessageDto>): String? = null   // cursor APIs often restart from the top
}
```

For **page-number APIs**:

```kotlin
override fun getRefreshKey(state: PagingState<Int, Doctor>): Int? =
    state.anchorPosition?.let { anchor ->
        state.closestPageToPosition(anchor)?.let { it.prevKey?.plus(1) ?: it.nextKey?.minus(1) }
    }
```

### ViewModel

```kotlin
@HiltViewModel
class DoctorsViewModel @Inject constructor(private val repo: DoctorRepository) : ViewModel() {
    private val query = MutableStateFlow("")

    val doctors: Flow<PagingData<DoctorUi>> = query
        .debounce(300)
        .flatMapLatest { q -> repo.pagedDoctors(q) }          // new Pager per query
        .map { paging -> paging.map(Doctor::toUi) }           // transformations BEFORE cachedIn
        .cachedIn(viewModelScope)                             // survive configuration changes; share
}

// Repository
fun pagedDoctors(q: String): Flow<PagingData<Doctor>> = Pager(
    config = PagingConfig(pageSize = 20, prefetchDistance = 10, enablePlaceholders = false),
    pagingSourceFactory = { DoctorsPagingSource(api, q) },   // a NEW instance each time (sources are single-use)
).flow
```

- **`cachedIn(viewModelScope)`** is essential. Without it, rotation reloads everything, and
  collecting twice crashes or duplicates work.
- `PagingData` transformations: `map`, `filter`, `insertSeparators` (for date headers like "Today",
  "Yesterday" in chat).
- **Don't put `PagingData` inside a `StateFlow<UiState>`.** Expose it as its own Flow (it isn't a
  normal value and can't be compared or copied).

---

## 3. Paging in Compose

```kotlin
@Composable
fun DoctorsList(viewModel: DoctorsViewModel) {
    val items = viewModel.doctors.collectAsLazyPagingItems()

    LazyColumn {
        items(
            count = items.itemCount,
            key = items.itemKey { it.id },                        // stable keys
            contentType = items.itemContentType { "doctor" },
        ) { index ->
            val doctor = items[index]                              // triggers loading near the end
            if (doctor != null) DoctorRow(doctor) else DoctorRowPlaceholder()
        }

        when (val append = items.loadState.append) {
            is LoadState.Loading -> item { LoadingFooter() }
            is LoadState.Error -> item { RetryFooter(onRetry = items::retry) }
            else -> {}
        }
    }

    when (val refresh = items.loadState.refresh) {
        is LoadState.Loading -> if (items.itemCount == 0) DoctorsShimmer()
        is LoadState.Error -> if (items.itemCount == 0) ErrorView(onRetry = items::refresh)
        is LoadState.NotLoading -> if (items.itemCount == 0 && items.loadState.append.endOfPaginationReached) DoctorsEmptyState()
    }
}
```

- **`items[index]`** both reads the item and signals Paging to prefetch. Use `items.peek(index)`
  to read without triggering a load.
- `items.refresh()` is for pull-to-refresh. `items.retry()` retries failed loads.
- Map `loadState.refresh` to your `UiStateWrapper` states: shimmer, error, empty.
- **Empty state:** check `refresh is NotLoading && itemCount == 0` (and for RemoteMediator, use
  `loadState.source`/`mediator` to avoid flashing "empty" before the network responds).

---

## 4. Network + database: RemoteMediator (offline-first paging)

```
LazyColumn ◄── PagingSource (from Room DAO) ◄── Room ◄── RemoteMediator writes pages ◄── API
```

Room provides the `PagingSource` automatically, and the mediator only fills the DB:

```kotlin
@Dao interface MessageDao {
    @Query("SELECT * FROM messages WHERE ticket_id = :ticketId ORDER BY sent_at DESC")
    fun pagingSource(ticketId: String): PagingSource<Int, MessageEntity>      // Room generates it; auto-invalidates on writes
    @Upsert suspend fun upsertAll(items: List<MessageEntity>)
    @Query("DELETE FROM messages WHERE ticket_id = :ticketId") suspend fun clear(ticketId: String)
}

@Entity(tableName = "remote_keys") data class RemoteKey(@PrimaryKey val ticketId: String, val nextCursor: String?)

@OptIn(ExperimentalPagingApi::class)
class MessagesRemoteMediator(
    private val ticketId: String,
    private val api: ChatApi,
    private val db: AppDatabase,
) : RemoteMediator<Int, MessageEntity>() {

    override suspend fun initialize(): InitializeAction =
        if (cacheIsFresh()) InitializeAction.SKIP_INITIAL_REFRESH else InitializeAction.LAUNCH_INITIAL_REFRESH

    override suspend fun load(loadType: LoadType, state: PagingState<Int, MessageEntity>): MediatorResult {
        val cursor = when (loadType) {
            LoadType.REFRESH -> null
            LoadType.PREPEND -> return MediatorResult.Success(endOfPaginationReached = true)   // newest first; nothing before
            LoadType.APPEND -> db.remoteKeyDao().get(ticketId)?.nextCursor
                ?: return MediatorResult.Success(endOfPaginationReached = true)
        }
        return try {
            val page = api.messages(ticketId, cursor, limit = state.config.pageSize)
            db.withTransaction {
                if (loadType == LoadType.REFRESH) { db.messageDao().clear(ticketId); db.remoteKeyDao().delete(ticketId) }
                db.remoteKeyDao().upsert(RemoteKey(ticketId, page.nextCursor))
                db.messageDao().upsertAll(page.items.map { it.toEntity(ticketId) })
            }
            MediatorResult.Success(endOfPaginationReached = page.nextCursor == null)
        } catch (e: CancellationException) { throw e }
          catch (e: Exception) { MediatorResult.Error(e) }
    }
}

fun pagedMessages(ticketId: String) = Pager(
    config = PagingConfig(pageSize = 30),
    remoteMediator = MessagesRemoteMediator(ticketId, api, db),
    pagingSourceFactory = { db.messageDao().pagingSource(ticketId) },
).flow
```

Benefits:
- **works offline** with cached pages,
- **new messages** written to Room (from WebSocket or push) appear automatically, because Room
  invalidates the PagingSource,
- one source of truth.

Remote keys store "where to continue" per list. Write them in the **same transaction** as the
items.

---

## 5. Backend side: cursor vs offset

(See file 01.) For paging, cursors matter even more:
- **Offset pagination with live data** (new messages arriving) shifts items, causing duplicates on
  the next page, or skipped items when something is deleted. Paging 3 then shows duplicates or
  crashes on duplicate keys in `LazyColumn` (`key` must be unique!).
- **Keyset/cursor:** `WHERE (sent_at, id) < (:lastSentAt, :lastId) ORDER BY sent_at DESC, id DESC
  LIMIT 30`. It's stable and uses an index. The cursor is often a base64 of `(sent_at, id)`, which
  is opaque to the client.
- Include a **tie-breaker** (id) in the ordering, because timestamps aren't unique.

---

## 6. Testing paging

### PagingSource unit test with `TestPager`

```kotlin
@Test fun `loads first page and next key`() = runTest {
    val api = FakeChatApi(pages = mapOf(null to Page(items = msgs(0..29), nextCursor = "c30")))
    val pager = TestPager(PagingConfig(pageSize = 30), MessagesPagingSource(api, "t1"))

    val result = pager.refresh() as PagingSource.LoadResult.Page
    assertEquals(30, result.data.size)
    assertEquals("c30", result.nextKey)
}
```

### Testing PagingData transformations
`asSnapshot()` (paging-testing) collects a `Flow<PagingData>` into a list, optionally scrolling:

```kotlin
val items: List<DoctorUi> = viewModel.doctors.asSnapshot { scrollTo(index = 50) }
assertEquals(70, items.size)
```

### RemoteMediator test
Use an in-memory Room DB + fake API, call `mediator.load(LoadType.REFRESH, pagingState)`, and
assert the DB contents and `endOfPaginationReached`.

---

## 7. When NOT to use Paging 3

Paging 3 adds real complexity:
- `PagingData` can't be inspected or modified like a list,
- item-level edits need DB writes or invalidation,
- a learning curve.

Skip it when:
- **The list is small and bounded** (a doctor's clinics, under ~200 items). Load it all, maybe
  with a Room Flow.
- **A simple "load more" button** is enough. A manual `List` + cursor in UiState is easier to
  reason about.
- **You need heavy client-side manipulation** (local filtering, reordering, multi-select across
  pages). That's awkward with PagingData.
- **Search-as-you-type over local data:** a Room query with `LIMIT` may be enough.

### Manual "load more" (simple alternative)

```kotlin
data class FeedState(val items: List<Item> = emptyList(), val cursor: String? = null, val isLoadingMore: Boolean = false, val endReached: Boolean = false)

fun loadMore() {
    val s = _state.value
    if (s.isLoadingMore || s.endReached) return
    _state.update { it.copy(isLoadingMore = true) }
    viewModelScope.launch {
        val page = repo.page(s.cursor)
        _state.update { it.copy(items = it.items + page.items, cursor = page.next, endReached = page.next == null, isLoadingMore = false) }
    }
}

// Trigger near the end of the list
val shouldLoadMore by remember { derivedStateOf {
    val last = listState.layoutInfo.visibleItemsInfo.lastOrNull()?.index ?: 0
    last >= listState.layoutInfo.totalItemsCount - 5
} }
LaunchedEffect(shouldLoadMore) { if (shouldLoadMore) viewModel.loadMore() }
```

---

## 8. Large data beyond lists

- **Memory:** 10,000 rich objects in memory can be tens of MB. Keep only IDs + visible data. Let
  Room hold the rest.
- **Lazy layouts already virtualize views.** The data list is the remaining memory cost, which is
  exactly what paging solves.
- **Big JSON responses:** stream-parse them (`Json.decodeFromStream`, or Okio sources) instead of
  loading 20 MB strings.
- **Big DB inserts:** batch them in transactions of about 500–1,000 rows.
- **`maxSize` in PagingConfig** drops far-away pages from memory for very long lists (requires
  placeholders or careful handling).

---

## Pitfalls

1. Forgetting `cachedIn(viewModelScope)`.
2. Reusing a PagingSource instance (they're single-use, so the factory must create new ones).
3. PagingData inside UiState StateFlows.
4. Offset pagination on live data → duplicate keys crash LazyColumn.
5. Showing "empty" while RemoteMediator's first refresh is still running.
6. Not writing remote keys and items in one transaction.
7. Using Paging for 30-item lists.
8. Transformations applied after `cachedIn` (repeated work).
9. Swallowing `CancellationException` in `load()`.

---

## Interview questions

1. Explain the Paging 3 components and how they interact.
2. What does `cachedIn` do, and why is it needed?
3. How does `getRefreshKey` work?
4. How does RemoteMediator enable offline paging? What are remote keys?
5. How do you show loading, error and empty states with Paging in Compose?
6. Why does offset pagination break with live data?
7. How do you test a PagingSource?
8. When would you avoid Paging 3?

---

## Exercises

1. **Chat paging.** In MedicaLab (your study project), add Paging 3 + RemoteMediator to a messages
   list, with date separators via `insertSeparators`. Test it offline.
2. **TestPager.** Write PagingSource tests for first page, next page, end of pagination and error.
3. **Memory comparison.** Load 10,000 items as a plain list vs Paging (with `maxSize`). Compare heap
   in the Memory Profiler.
4. **Load-more.** Implement the manual load-more pattern for one list in the patient app (if
   applicable) and compare its complexity with Paging.
5. **Keyset SQL.** Write the keyset pagination SQL (with tie-breaker) for messages in Room or on a
   backend and verify it with `EXPLAIN QUERY PLAN`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Paging library overview**: https://developer.android.com/topic/libraries/architecture/paging/v3-overview
  - Architecture (repository, ViewModel, UI layers), benefits, and components.
- **Load and display paged data**: https://developer.android.com/topic/libraries/architecture/paging/v3-paged-data
  - Writing a PagingSource, keys, `getRefreshKey`, Pager, `cachedIn`.
- **Page from network and database**: https://developer.android.com/topic/libraries/architecture/paging/v3-network-db
  - RemoteMediator, remote keys, `initialize()`, and caching strategies.
- **Manage and present loading states**: https://developer.android.com/topic/libraries/architecture/paging/load-state
  - The LoadState model (source vs mediator), headers and footers, and retry.
- **Transform data streams**: https://developer.android.com/topic/libraries/architecture/paging/v3-transform
  - `map`, `filter`, `insertSeparators`, and where to apply them relative to `cachedIn`.
- **Test your Paging implementation**: https://developer.android.com/topic/libraries/architecture/paging/test
  - TestPager, `asSnapshot`, and testing RemoteMediator.
- **Paging Compose (`collectAsLazyPagingItems`)**: https://developer.android.com/reference/kotlin/androidx/paging/compose/package-summary
  - `itemKey`, `itemContentType`, and `LazyPagingItems` APIs.
- **Paging 3 overview**: https://developer.android.com/topic/libraries/architecture/paging/v3-overview
  - The library structure, network + database paging, and links to samples. (The old codelab now redirects here.)

### Articles and talks (search by exact title)
- **"Paging 3: Simplifying paging"**, Florina Muntenescu, Android Dev Summit 2020
  - Why Paging 3 was rewritten (Kotlin-first, coroutines), the core concepts, and RemoteMediator.
- **"Pagination: You're (probably) doing it wrong"** / **"Keyset pagination"**, Markus Winand
  (use-the-index-luke.com/no-offset)
  - Why OFFSET is slow and unstable, and how to implement keyset pagination with indexes.
- **"Evolving API Pagination at Slack"**, Slack engineering blog
  - A real-world migration from offset to cursor pagination, with lessons learned.
- **"Paging 3 with Jetpack Compose"**, *ProAndroidDev* (Medium)
  - Compose integration, load states and placeholders in practice.

---

## Checklist

- [ ] I implemented network-only and RemoteMediator paging
- [ ] I mapped load states to shimmer, error and empty states correctly
- [ ] I tested PagingSources and transformations
- [ ] I can argue when not to use Paging
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
