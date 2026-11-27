# Relational vs document databases

## Definitions

- **Relational (SQL)**: data lives in **tables** with a fixed schema. Rows are linked by keys, and you query across tables with **joins**. Strong transactional guarantees (**ACID**: atomic, consistent, isolated, durable).
- **Document (a NoSQL family)**: data lives as self-contained **documents** (nested, JSON-like), usually with a flexible schema. Related data is typically **embedded** in one document rather than joined.

## Core modelling difference

- Relational: **normalise**. Store each fact once and reference it, then join at read time. This optimises for flexible querying and consistency.
- Document: **denormalise**. Store data together in the shape it's read, so one read fetches everything. This optimises for known access patterns and locality.

## Comparison

|  | Relational | Document |
| --- | --- | --- |
| Schema | Enforced up front (schema-on-write) | Flexible, enforced by app (schema-on-read) |
| Relationships | First-class: joins, foreign keys | Embedded or manual references; joins limited or costly |
| Transactions | Strong multi-row/table ACID | Strong within one document; multi-document is weaker or costlier |
| Query flexibility | High: ad hoc queries over any column | Best for the access patterns you designed for |
| Duplication | Minimal | Common (denormalised copies can drift) |
| Horizontal scaling | Harder (joins and transactions span nodes) | Easier: documents are self-contained, so they shard naturally |
| Evolving data shape | Migrations required | Easy to add fields; old and new shapes coexist |

## Relational

**Pros:** integrity (constraints, foreign keys), powerful ad hoc querying, mature transactional guarantees, a single source of truth with no duplication.

**Cons:** schema changes can be heavy, joins get expensive at scale, scaling writes horizontally is harder, and object/table impedance mismatch.

**Example** an order system. Customers, orders, products and payments are all related, and you need transactions (charge and decrement stock together, or neither) and ad hoc reporting like "revenue per customer per month".

## Document

**Pros:** fast single-read access for aggregate-shaped data, flexible schema, natural fit for hierarchical data, easier horizontal sharding.

**Cons:** duplicated data must be kept in sync by you, cross-document consistency and joins are weak, changing access patterns later can force a remodel, and "schemaless" really means the schema moves into application code.

**Example** a content or product catalogue. Each item is read and written as one self-contained blob, and different items carry different attributes. Fetching one document gives the whole page, and you never join across items.

## Choosing

- **Relational** when data is highly related, integrity and transactions matter, and query patterns are unpredictable or evolving.
- **Document** when data is naturally aggregate-shaped (read and written as a unit), the schema varies or evolves quickly, or you need easy horizontal scale.
- Not exclusive: many relational engines support JSON columns, and many document stores now offer transactions. The gap is narrowing, so decide on **access patterns and consistency needs**, not the label.

**Insight:** you're choosing **where complexity lives**. Relational pays at read time (joins) to keep writes simple and consistent. Document pays at write time (maintaining copies) to keep reads simple and fast. Design the document model around your queries; design the relational model around your data.

**Rule of thumb:** if you keep asking "how do these things relate?", use relational. If you keep asking "give me everything about this one thing?", use document.

## Quiz

1. What is the core modelling difference between normalised and denormalised data?
2. What does ACID stand for, and why does it matter for relational stores?
3. Why do document stores shard more naturally than relational ones?
4. What does "schemaless" actually mean in practice?
5. What problem does denormalisation introduce, and who is responsible for solving it?
6. When is a document model a poor fit?
7. Why is "SQL vs NoSQL" a misleading framing?
8. Data is read as one aggregate and rarely queried across entities. Which model, and why?
9. You need ad hoc reporting across many entity types. Which model, and why?
10. Explain "relational pays at read time, document pays at write time".