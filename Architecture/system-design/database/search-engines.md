# Search Engines (Elasticsearch)

## What it is

A search engine indexes documents so that **full-text, fuzzy and ranked queries** are fast. It is a specialised secondary data store, not usually the system of record. Elasticsearch is a distributed engine.

## Why not just use the database?

Databases handle exact matches and prefix lookups well. They struggle with:

- Matching words anywhere inside large text (`LIKE '%term%'` can't use a B-tree, so it scans).
- **Relevance ranking** (best match first, not just any match).
- Typos, synonyms, stemming (run/running/ran).
- Faceted filtering and aggregations over many fields at once.

## Core mechanism: the inverted index

Normal index: document → words. **Inverted index**: word → list of documents containing it (a *postings list*).

Indexing pipeline (**analysis**):

1. **Tokenise**: split text into terms.
2. **Normalise**: lowercase, strip accents.
3. **Filter**: remove stop words (the, a), apply stemming and synonyms.
4. Store each term → document IDs (plus positions and frequencies).

Query text goes through the same analysis, so terms match. Multi-word queries intersect or union postings lists, which is fast.

## Relevance scoring

- **TF (term frequency)**: more occurrences in a document → more relevant.
- **IDF (inverse document frequency)**: rare terms count more than common ones.
- **Field length normalisation**: a match in a short title beats one in a long body.
- Modern engines default to **BM25**, a refinement of TF-IDF. You can boost fields (title > body).

## Distributed architecture

- **Index**: a logical collection of documents (loosely, a table).
- **Shard**: an index is split into shards (the sharding topic applies directly). Each shard is a self-contained Lucene index.
- **Replica**: copies of shards for availability and read throughput.
- **Query flow**: the request fans out to all shards (scatter-gather), each returns its top results, and a coordinator merges them.
- **Segments**: Lucene writes immutable segments, merged in the background.
- **Near-real-time**: new documents become searchable only after a periodic **refresh** (about 1 second by default). Not immediate.

## Typical architecture

The primary database stays the **source of truth**. Data is copied into the search index via change events, a queue, or a periodic sync. The app queries search for discovery, then fetches full records from the database if needed.

## Tradeoffs

|  | Pros | Cons |
| --- | --- | --- |
| Search engine | Fast, ranked, flexible text queries; powerful aggregations; scales horizontally | Eventual consistency with the source; extra system to run; reindexing effort |
| Database only | Simpler; transactional; one source of truth | Poor text search and relevance at scale |

**Cons in detail**:

- **Not a primary store**: weak transactional guarantees, no joins in the relational sense, and historically weaker durability stories.
- **Sync lag and drift**: the index can fall behind or diverge from the source.
- **Mapping lock-in**: changing how a field is analysed generally requires **reindexing** the data.
- **Resource heavy**: memory and disk hungry; shard count must be planned (too many small shards hurts).
- **Deep pagination is costly**: each shard must produce all results up to the offset.
- **Denormalised**: relationships are flattened into documents.

## Other uses

Log and event analytics, autocomplete, geo search, metrics aggregation, and increasingly **vector (semantic) search** using embeddings.

## When to use

- Full-text search, relevance ranking, autocomplete, faceted navigation.
- Log or event exploration with heavy aggregation.
- Avoid as the sole store for transactional or authoritative data.
- Avoid if simple filtering on indexed columns is enough.

## Insight

A search engine is **a read-optimised, precomputed view** of your data. Like a database index and a cache, it moves work from query time to write time. Unlike them, it lives in a separate system, so you inherit a **consistency and synchronisation problem**.

## Quiz

1. What problem does a search engine solve that a regular database index doesn't?
2. Explain an inverted index.
3. What happens during analysis, and why must queries go through it too?
4. What do TF and IDF capture in relevance scoring?
5. How do sharding and replication apply to a search index?
6. Why might a document you just indexed not appear in search results immediately?
7. Why shouldn't a search engine usually be your system of record?
8. How would you keep a search index in sync with your primary database? Name one risk.
9. Why does changing a field's analysis settings usually require reindexing?
10. Name a scenario where a plain database query is a better choice than a search engine.