---
title: "Can I drop this index?"
date: 2027-01-01
tags: ["pg_mon", "indexes", "monitoring"]
---

You are cleaning up a database. The `orders` table has four indexes, and every one of them takes disk space and adds work to writes. So you ask PostgreSQL which ones are really used:

```sql
SELECT indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY idx_scan DESC;
```

```text
    indexrelname     | idx_scan | size
---------------------+----------+-------
 orders_pkey         |     5000 | 64 MB
 orders_customer_idx |      992 | 21 MB
 orders_created_idx  |        9 | 64 MB
 orders_amount_idx   |        0 | 64 MB
```

Two indexes are clearly busy, and one has never been touched. But what about `orders_created_idx`? It takes 64 MB and has been used nine times. It is tempting to drop it and move on.

Would you?

## The number that is missing

Nine scans tell you how often the index was used. They don’t tell you who used it. It could be a forgotten script, or it could be something a customer is waiting for.

The usual tools don’t answer this directly. `pg_stat_user_indexes` knows the indexes but not the queries. `pg_stat_statements` knows the queries but not the indexes. So people read through `EXPLAIN` plans, search the application code, or drop the index and wait to see who complains.

## Asking the question directly

This is the kind of question I want to answer with [pg\_mon](https://github.com/RafiaSabih/pg_mon), a small PostgreSQL extension whose first release is now out. While your queries run, it remembers which indexes and tables each of them used. Join it with `pg_stat_statements` for the query text, and the question becomes plain SQL:

```sql
SELECT s.calls, s.query
FROM pg_mon m
JOIN pg_stat_statements s USING (userid, dbid, queryid)
WHERE 'orders_created_idx'::regclass = ANY (m.index_scans || m.bitmap_scans);
```

```text
 calls |                                               query
-------+----------------------------------------------------------------------------------------------------
  1000 | SELECT id, created_at, amount FROM orders WHERE customer_id = $1 ORDER BY created_at DESC LIMIT $2
     1 | SELECT date_trunc($1, created_at) AS day, sum(amount)                                             +
       | FROM orders                                                                                       +
       | WHERE created_at >= $2 AND created_at < $3                                                        +
       | GROUP BY 1
```

The second query is a weekly sales report. You might have guessed that one.

The first one is the surprise. It shows customers their latest orders, and it looks like a job for the index on `customer_id`. Most of the time it is: `calls` counts every run of the query, and 992 of the 1,000 runs did use that index. The other eight used the one you were about to drop.

## Who are those eight?

They all belong to one customer. In this shop, a single very large customer has 40% of the 3 million orders. For them, collecting all their orders and sorting them is slow. Walking back through the newest orders until 20 of theirs turn up is much faster, and that is what `orders_created_idx` is for.

I tried that customer’s query on my test server, with and without the index:

|  | Time | What PostgreSQL does |
| --- | --- | --- |
| With `orders_created_idx` | 0.6 ms | Reads 48 index entries |
| Without it | 115 ms | Reads all 3 million orders |

Dropping the “almost unused” index would have made this page about 180 times slower, for your biggest customer only.

## The whole list at once

You can also turn the question around and see how many different queries depend on each index:

```sql
SELECT i.indexrelname, i.idx_scan, count(m.queryid) AS queries
FROM pg_stat_user_indexes i
LEFT JOIN pg_mon m
       ON i.indexrelid::regclass = ANY (m.index_scans || m.bitmap_scans)
WHERE i.relname = 'orders'
GROUP BY 1, 2
ORDER BY 2 DESC;
```

```text
    indexrelname     | idx_scan | queries
---------------------+----------+---------
 orders_pkey         |     5000 |       1
 orders_customer_idx |      992 |       1
 orders_created_idx  |        9 |       2
 orders_amount_idx   |        0 |       0
```

The index with nine scans serves more kinds of queries than the one with 5,000. The one to look at is `orders_amount_idx`.

A word of caution before you drop even that one. pg\_mon sees the queries that clients send, not statements inside functions or foreign key checks, and it starts from zero after a restart. Let it run long enough to include your monthly jobs, and check that the index does not enforce a constraint.

## Try it on your own indexes

pg\_mon works with PostgreSQL 15 to 19. The [README](https://github.com/RafiaSabih/pg_mon/blob/v1.1.0/README.md) explains how to install it. The examples here ran on pg\_mon 1.1.0 and PostgreSQL 19, with generated data.

If you find an index that is used by something unexpected, I would love to hear about it in the [issue tracker](https://github.com/RafiaSabih/pg_mon/issues).

## Next time

Suppose you had dropped that index after all. One customer now waits, and everyone else is fine. The average time of the query is still around 2 ms, so your dashboard looks healthy.

How would you ever notice? That is the next case.
