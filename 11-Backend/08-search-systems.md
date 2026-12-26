# Search Systems: Full-Text Search, Elasticsearch/OpenSearch and Arabic Search

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01, 04 and 07 of this phase, Phase 13 file 06 (autocomplete problem)

## Why it matters

"Find a cardiologist near Nasr City who speaks French and is available tomorrow" is a **search**
problem, not a SQL `LIKE '%…%'` problem. Users expect search to be fast, typo-tolerant, ranked by
relevance, filterable, and to work in **Arabic and English** (including mixed and transliterated
text).

Search shows up in almost every product and in system design interviews. This file covers how
full-text search works, when PostgreSQL is enough, how to use Elasticsearch/OpenSearch, the specific
challenges of Arabic, and how to keep the search index in sync with your database.

---

## 1. How full-text search works

### The inverted index
Instead of scanning every document, the engine keeps a map from **terms** to the documents containing
them (like the index at the back of a book).

```
"cardiology" → [doc 3, doc 17, doc 42]
"cairo"      → [doc 3, doc 8, doc 42]
query "cardiology cairo" → intersect → [doc 3, doc 42] → rank
```

### Analysis (text → terms)
Both documents and queries go through an **analyzer**:
1. **Character filters:** strip HTML, normalize characters.
2. **Tokenizer:** split text into tokens (words).
3. **Token filters:** lowercase, remove stop words ("the", "في"), **stemming** ("doctors" → "doctor",
   "الأطباء" → "طبيب" with an Arabic stemmer), synonyms ("ENT" ↔ "otolaryngology" ↔ "أنف وأذن"),
   n-grams for partial matching.

**The same analysis must apply at index time and query time**, or matches fail.

### Ranking (relevance)
- **BM25** (the default in Lucene-based engines): scores a document higher when query terms appear
  often in it (term frequency, with diminishing returns), when the terms are rare across all documents
  (inverse document frequency), and adjusts for document length.
- **Business signals** combined with text relevance: rating, distance, availability, bookings,
  verified profile, freshness (`function_score`, rank features).
- **Field boosts:** a match in `name` or `specialty` matters more than in `bio`.

---

## 2. Options: from PostgreSQL to dedicated engines

| Option | Good for | Limits |
|---|---|---|
| **PostgreSQL full-text search** (`tsvector`, `tsquery`, GIN index) + **`pg_trgm`** (trigram similarity for typos and partial matches) | small/medium data, one database, simple ranking; transactional consistency | weaker relevance tuning, limited language analyzers (no built-in Arabic stemmer), facets at scale are harder |
| **Elasticsearch / OpenSearch** (Lucene-based) | rich analyzers (Arabic included), relevance tuning, facets/aggregations, geo search, scale | a separate system to operate and sync; eventual consistency |
| **Meilisearch / Typesense** | simple, fast typo-tolerant search for apps, easy setup | fewer advanced features than Elasticsearch |
| **Managed search** (Algolia, Elastic Cloud, Amazon OpenSearch Service) | no operations, great developer experience | cost at scale, vendor lock-in, data residency |
| **Vector / semantic search** (pgvector, OpenSearch k-NN, dedicated vector DBs) | meaning-based search ("chest pain doctor" → cardiologist), RAG for AI features | needs embeddings, combined with keyword search for precision (**hybrid search**) |

**Start with PostgreSQL** (+ `pg_trgm`) for MedicaLab. Move to OpenSearch when you need better
Arabic analysis, facets, relevance tuning or scale.

```sql
-- PostgreSQL: trigram index for typo-tolerant name search
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX doctors_name_trgm ON doctors USING gin (normalized_name gin_trgm_ops);
SELECT id, name FROM doctors
WHERE normalized_name % normalize_ar($1)              -- similarity above threshold (normalize_ar = your SQL function)
ORDER BY similarity(normalized_name, normalize_ar($1)) DESC LIMIT 20;
```

---

## 3. Elasticsearch / OpenSearch essentials

```json
PUT /doctors
{
  "settings": {
    "analysis": {
      "analyzer": {
        "ar_custom": {
          "tokenizer": "standard",
          "filter": ["lowercase", "decimal_digit", "arabic_normalization", "arabic_stop", "arabic_stemmer"]
        }
      },
      "filter": {
        "arabic_stop":    { "type": "stop", "stopwords": "_arabic_" },
        "arabic_stemmer": { "type": "stemmer", "language": "arabic" }
      }
    }
  },
  "mappings": {
    "properties": {
      "name":        { "type": "text", "fields": { "ar": { "type": "text", "analyzer": "ar_custom" }, "en": { "type": "text", "analyzer": "english" } } },
      "specialty":   { "type": "keyword" },
      "languages":   { "type": "keyword" },
      "location":    { "type": "geo_point" },
      "rating":      { "type": "float" },
      "nextFreeSlot":{ "type": "date" },
      "suggest":     { "type": "search_as_you_type" }
    }
  }
}
```

```json
GET /doctors/_search
{
  "query": {
    "function_score": {
      "query": {
        "bool": {
          "must":   [{ "multi_match": { "query": "قلب", "fields": ["name.ar^3", "name.en^3", "specialtyText.ar^2", "bio.ar"], "fuzziness": "AUTO" } }],
          "filter": [
            { "term": { "languages": "fr" } },
            { "geo_distance": { "distance": "10km", "location": { "lat": 30.05, "lon": 31.34 } } },
            { "range": { "nextFreeSlot": { "lte": "now+1d/d" } } }
          ]
        }
      },
      "functions": [
        { "field_value_factor": { "field": "rating", "modifier": "log1p" } },
        { "gauss": { "location": { "origin": "30.05,31.34", "scale": "3km" } } }
      ]
    }
  },
  "aggs": { "by_specialty": { "terms": { "field": "specialty" } } }
}
```

- **`text`** fields are analyzed (full-text); **`keyword`** fields are exact (filters, facets,
  sorting).
- **Filters** (in `filter`) don't affect the score and are cached; use them for yes/no conditions.
- **Aggregations** give facets ("Cardiology (12)", "Dermatology (7)").
- **Index design:** one index per entity (doctors, clinics), **aliases** for zero-downtime reindexing
  (build `doctors_v2`, switch the alias), sensible shard counts (don't over-shard small indexes).
- **Pagination:** `search_after` for deep pages, not large `from` values.
- **OpenSearch vs Elasticsearch:** OpenSearch is the open-source fork (Apache 2.0) led by AWS after
  Elastic's 2021 license change. Elasticsearch later added an AGPL option. The APIs are mostly
  similar; check feature differences before choosing.

---

## 4. Arabic search challenges

| Challenge | Example | Solution |
|---|---|---|
| **Letter variants** | أحمد / احمد / إحمد; مستشفى / مستشفي; مدرسة / مدرسه | normalization: unify alef forms (أ إ آ → ا), ya/alef maqsura (ى → ي), ta marbuta (ة → ه) |
| **Diacritics (tashkeel)** | مُحَمَّد vs محمد | strip diacritics and tatweel (ـ) |
| **Rich morphology** | طبيب، أطباء، الطبيب، بالطبيب، طبيبة | light stemming (remove prefixes like ال، بال، و and suffixes); full root stemming can over-match |
| **Arabic-Indic digits** | ٠١٠٠١٢٣٤٥٦٧ vs 01001234567 | `decimal_digit` filter: convert to ASCII digits |
| **Mixed scripts and transliteration** | "dr ahmed", "د. أحمد", "Ahmad", "a7mad" (Franco-Arabic) | index both scripts; transliteration synonyms or a transliteration step; phonetic/fuzzy matching |
| **Dialect vs Modern Standard Arabic** | "دكتور سنان" (Egyptian) vs "طبيب أسنان" | synonym lists built from real query logs |
| **Right-to-left display** | highlighting matched text in RTL UI | the client handles bidi text; return highlight offsets/fragments from the engine |

- **Use real query logs** to find what users type and what fails ("zero result" queries). They are the
  best source for synonyms and normalization rules.
- Apply the **same normalization on the client** for local search (Room FTS, Phase 13 file 07) so
  offline and online search behave alike.

---

## 5. Keeping the index in sync

The database is the **source of truth**; the search index is a **derived read model** (CQRS, Phase 11
file 07).

| Approach | How | Trade-offs |
|---|---|---|
| **Dual write** in the app | save to DB, then index | inconsistent on failures (avoid) |
| **Outbox / domain events** | `DoctorUpdated` event → indexer consumer updates the document | reliable, eventual; needs idempotent consumers |
| **CDC** (Debezium on PostgreSQL WAL → Kafka → indexer) | streams every change | no app changes; more infrastructure |
| **Periodic full reindex** | rebuild into a new index and switch the alias | simple; plus incremental updates for freshness |

- **Fast-changing fields** (availability, "next free slot") may be better fetched live from the
  scheduling service for the top results, or updated through a separate lightweight pipeline.
- **Deletions and privacy:** removing a doctor (or a GDPR erasure request) must remove the document
  quickly. Don't index sensitive medical data in a general search cluster.

---

## 6. Measuring search quality

- **Online metrics:** click-through rate on results, **zero-result rate**, position of the clicked
  result, conversion (search → booking), query reformulations.
- **Offline evaluation:** a set of queries with judged relevant results; metrics like precision@k,
  recall and **NDCG**. Run it before changing analyzers or ranking.
- **A/B test** ranking changes (Phase 16 file 04).
- **Latency:** p95 < 200 ms for search, < 100 ms for autocomplete.

---

## Pitfalls

- `LIKE '%term%'` on large tables (full scans, no ranking, no typo tolerance).
- Different analyzers at index time and query time.
- No Arabic normalization (users miss results because of أ/ا or ة/ه).
- Dual writes to DB and index.
- Over-sharding small indexes; deep pagination with `from`.
- Indexing sensitive medical data broadly.
- Changing ranking without measuring.

---

## Interview questions

1. What is an inverted index, and how does an analyzer work?
2. How does BM25 rank documents? How do you mix in business signals?
3. When is PostgreSQL full-text search enough, and when do you need Elasticsearch/OpenSearch?
4. What makes Arabic search hard, and how do you handle it?
5. How do you keep a search index in sync with the database?
6. How do you reindex with zero downtime?
7. How do you measure search quality?

---

## Exercises

1. **Postgres first.** Add `pg_trgm` search on normalized doctor names to MedicaLab, with an SQL Arabic
   normalization function, and test 20 tricky queries (أ/ا, ة/ه, diacritics, Arabic digits).
2. **OpenSearch.** Run OpenSearch in Docker, create the `doctors` index with Arabic and English
   analyzers, and implement filtered, geo-ranked search with specialty facets.
3. **Sync.** Feed the index from `DoctorUpdated` events via the outbox (Phase 11 file 07); do a
   zero-downtime reindex with an alias switch.
4. **Franco-Arabic.** Build a small transliteration synonym list ("a7mad" → "احمد", "dr" → "دكتور") and
   measure the improvement on a query list.
5. **Quality.** Create 30 judged queries and compute precision@5 before and after an analyzer change.

---

## Resources (with what you'll learn there)

### Official documentation
- **PostgreSQL: Full Text Search** and **pg_trgm**: https://www.postgresql.org/docs/current/textsearch.html and https://www.postgresql.org/docs/current/pgtrgm.html
  - `tsvector`, ranking, GIN indexes and trigram similarity.
- **Elasticsearch: Text analysis (including the Arabic analyzer)**: https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html
  - Analyzers, tokenizers, token filters, language analyzers and testing them with `_analyze`.
- **OpenSearch documentation**: https://opensearch.org/docs/latest/
  - Indexing, queries, aggregations, k-NN/vector search and operations.
- **Elasticsearch: function_score and geo queries**: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-function-score-query.html
  - Combining text relevance with distance, ratings and other signals.
- **Debezium documentation**: https://debezium.io/documentation/
  - CDC from PostgreSQL to keep search indexes in sync.

### Books and articles (search by exact title)
- **"Relevant Search"** (Doug Turnbull and John Berryman, Manning)
  - How to engineer and tune relevance in Elasticsearch/Solr.
- **"Introduction to Information Retrieval"** (Manning, Raghavan, Schütze; free online)
  - The theory: inverted indexes, scoring, evaluation metrics like precision and NDCG.
- **"Elasticsearch: The Definitive Guide"** (free online, older but still useful for concepts)
  - Analysis, relevance and aggregations explained in depth.
- **"Practical BM25"** (Elastic blog, 3 parts)
  - How BM25 scoring works and how its parameters affect results.
- **Arabic NLP resources** (search: "Arabic light stemming Larkey", "CAMeL Tools")
  - Light stemming research and modern Arabic text processing tools.

---

## Checklist

- [ ] I understand inverted indexes, analyzers and BM25 ranking
- [ ] I can choose between PostgreSQL search, Elasticsearch/OpenSearch, simpler engines and vector search
- [ ] I can design an index with mappings, filters, facets, geo ranking and aliases
- [ ] I handle Arabic normalization, stemming, digits and transliteration
- [ ] I keep the index in sync through events or CDC, and reindex with zero downtime
- [ ] I measure search quality online and offline

## My notes

_Write your 5-line summary here after finishing the file._
