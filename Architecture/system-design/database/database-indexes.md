# Database indexes

## Definition

An **index** is a separate data structure that maps column values to row locations, so the database can find rows without scanning the whole table. It's the same idea as a book's index: extra storage and maintenance cost in exchange for fast lookup.

Without an index the database does a **full table scan** (O(n)). With one it does an index lookup (typically O(log n)).

## How they work (low level)

- **B-tree (B+tree)**: the default. A balanced, sorted tree with high fan-out (hundreds of children per node), so even billions of rows need only about 3-5 page reads. Leaves are linked in order, which supports **equality, range queries and ORDER BY**.
- **Hash index**: hash of key to location. O(1) equality lookups, but **no ranges or ordering**.
- **Others**: bitmap (low-cardinality analytics), full-text (inverted index), geospatial, LSM-tree-based (write-optimised storage engines).

## Key concepts

| Concept | Meaning |
| --- | --- |
| **Clustered** | The table rows are physically stored in index order. Only one per table. |
| **Non-clustered (secondary)** | A separate structure pointing back to rows. Many allowed. |
| **Composite** | Index on multiple columns. **Column order matters**: it serves queries using a *leftmost prefix* of the columns. |
| **Covering** | The index contains every column the query needs, so the table itself is never touched. |
| **Unique** | Index that also enforces uniqueness. |
| **Cardinality / selectivity** | How many distinct values a column has. High selectivity (e.g. email) benefits most; low (e.g. boolean) rarely helps. |

## Tradeoffs

|  | Effect |
| --- | --- |
| Reads | Much faster for matching queries |
| Writes | Slower: every insert, update or delete must also update each index |
| Storage | Each index consumes disk and memory |
| Planning | The query planner must pick the right one; stale statistics lead to bad choices |

## Pros / cons

**Pros:** large read speedups, enforce uniqueness, enable efficient sorting and joins, avoid scanning.

**Cons:** write amplification, space cost, too many indexes slow down writes and clutter planning, and indexes only help queries shaped to use them.

## When an index doesn't help

- Functions or casts on the indexed column (`WHERE lower(email) = ...`) unless it's a function-based index.
- Leading wildcards (`LIKE '%abc'`).
- Low-selectivity columns, or queries returning a large fraction of the table (a scan is cheaper than bouncing between index and table).
- Composite index used without its leftmost column.
- Tiny tables.

## Practical guidance

- Index for **actual query patterns**: columns in `WHERE`, `JOIN`, `ORDER BY`.
- Put **equality columns first, range column last** in a composite index.
- Use the query plan (`EXPLAIN`) to verify, not guess.
- Drop unused and redundant indexes (an index on `(a, b)` makes one on `(a)` redundant).
- Indexes on write-heavy tables need extra scrutiny.

**Insight:** an index is **precomputed work paid for at write time to save work at read time**. It's the same tradeoff as caching and denormalisation, applied inside the database. The skill is indexing for the queries you actually run, not for every column.

## Quiz

1. What problem does an index solve, and what is the cost?
2. Why do B-trees need so few disk reads even for huge tables?
3. B-tree vs hash index: which operations does each support?
4. Clustered vs non-clustered index: what's the difference, and why only one clustered?
5. A composite index on `(country, city)`. Which of these use it: `country`, `city`, both?
6. What is a covering index and why is it fast?
7. Why might the planner ignore an index on a boolean column?
8. Name two query patterns that prevent index use.
9. Why do too many indexes hurt a write-heavy table?
10. Relate indexes to the cache-penetration discussion: why is a lookup by an indexed key cheap, and what changes if it's unindexed?