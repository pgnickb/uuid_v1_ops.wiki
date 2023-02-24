# UUID v1

What makes UUID v1 special is the fact that it stores the generation timestamp within it's first 64bits. This sounds nice and very promising, but the problem is the bit-layout of this timestamp:

```
time_low   version
    |         |
v------v      V
bc2cd750-a63b-11ed-84a2-123456789112
         ^--^  ^-^
          |     |
          |  time_hi
          |
        time_mid

```
The most significant bits of the timestamp are roughly in the middle of the UUID itself. This results in near-random sort order when using naive sort.

This extension adds an `opclass` to support sorting UUID v1 the way it's supposed to be. As a result, users get nice performance bonuses for ingest-heavy workloads, additional utility through being able to sort based on the timestamp encoded within the UUID and the ability to extract the said timestamp. The performance bonuses are a big topic and will be covered later.

# Leveraging the benefits

The first step is of course to create the extension:
```SQL
create extension uuid_v1_ops
```

This will add several operators and a `btree` operator class to the current schema in the `search_path`. The operator class is called `uuid_v1_ops` and it can be used to create an index on UUID columns like so:

```SQL
create table v1(u uuid);
create index on v1(u uuid_v1_ops);
```

That's it. We can now benefit from all the bonuses mentioned above!

Lets populate the table with some data.
```SQL
\copy v1 from ~/temp/40_mil_uuids
vacuum analyze v1;
```

(The file above was generated with `uuidgen -t` and some bit-fiddling).

We can use our index for exact match look-ups:

```SQL
explain analyze select * from v1 where u = '95419504-a6bd-1001-b605-60dd8ef63993';
┌───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                    QUERY PLAN                                                     │
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Index Only Scan using v1_u_idx on v1  (cost=0.56..4.58 rows=1 width=16) (actual time=0.051..0.054 rows=1 loops=1) │
│   Index Cond: (u = '95419504-a6bd-1001-b605-60dd8ef63993'::uuid)                                                  │
│   Heap Fetches: 0                                                                                                 │
│ Planning Time: 0.172 ms                                                                                           │
│ Execution Time: 0.104 ms                                                                                          │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

However to use our index for comparison filters we need to use custom UUID v1 specific operators: `~>`, `~<`, `~>=`, `~<=`. This is done mainly to not introduce any unexpected behavior for the users who opted into non-v1 UUIDs. Thus a simple comparison query would look like this:

```SQL
explain analyze select * from v1 where u ~> '95419504-a6bd-1001-b605-60dd8ef63993' order by u  limit 10 ;
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                      QUERY PLAN                                                  │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Limit  (cost=2180247.38..2180247.40 rows=10 width=16) (actual time=5464.626..5464.628 rows=10 loops=1)           │
│   ->  Sort  (cost=2180247.38..2280237.74 rows=39996144 width=16) (actual time=5464.623..5464.624 rows=10 loops=1)│
│         Sort Key: u                                                                                              │
│         Sort Method: top-N heapsort  Memory: 25kB                                                                │
│         ->  Index Only Scan using v1_u_idx on v1  (actual time=0.043..2826.625 rows=39999000 loops=1)            │
│               Index Cond: (u ~> '95419504-a6bd-1001-b605-60dd8ef63993'::uuid)                                    │
│               Heap Fetches: 0                                                                                    │
│ Planning Time: 0.171 ms                                                                                          │
│ Execution Time: 5464.670 ms                                                                                      │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The plan looks good, at least we're using our index! (note the `~>` operator) 
But the query is incredibly slow, it took more than 5 seconds to fetch 10 tuples. And the plan shows clearly what the issue is: we fetch a lot of rows and then sort them to only keep the top 10. 

This happens because by default PostgreSQL uses the default operator class's `>` operator for sorting, which means our `order by` clause can't benefit from the index we've just created. However it is possible to tell PostgreSQL what ordering we expect with the `using` clause:

```SQL
explain analyze select * from v1 where u > '95419504-a6bd-1001-b605-60dd8ef63993' order by u using ~> limit 10 ;
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│                                      QUERY PLAN                                               │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ Limit  (cost=0.56..0.92 rows=10 width=16) (actual time=0.034..0.040 rows=10 loops=1)          │
│   ->  Index Only Scan Backward using v1_u_idx on v1 (actual time=0.032..0.036 rows=10 loops=1)│
│         Filter: (u > '95419504-a6bd-1001-b605-60dd8ef63993'::uuid)                            │
│         Heap Fetches: 0                                                                       │
│ Planning Time: 0.137 ms                                                                       │
│ Execution Time: 0.075 ms                                                                      │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

And thus we've completely eliminated the `sort` plan node, as PostgreSQL was able to understand that the sort order we've requested matches that of the Backward Index Scan on our index.

# Extracting the timestamp

It might be useful to not only sort by the timestamp encoded in the UUID, but also to examine it. After all it has at the very least some forensic value and depending on your application, it can have some special meaning. It is beyond the goals of this write-up to explore potential advantages and disadvantages of relying on this data, however since it's their, one should be able to access it. And access it we can!

```SQL
select uuid_v1_get_timestamptz(uuid'bc2cd750-a63b-11ed-84a2-123456789112');
┌────────────────────────────┐
│   uuid_v1_get_timestamptz  │
├────────────────────────────┤
│ 2023-02-06 17:31:40.869+01 │
└────────────────────────────┘
```

Note however, that PostgreSQL type `timestamptz` is less precise than that encoded within UUID, thus some loss of precision is expected.
Furthermore, PostgreSQL's `timestamptz` type is incapable of representing the least possible UUID v1 timestamp. The smallest possible UUID v1 that can be interpreted as `timestamptz` is `00000000-0000-1000-8000-000000000000` and corresponds to the UUID v1 epoch -- the beginning of the Gregorian calendar: `1582-10-15 00:00:00 UTC`.

# Making sure we're dealing with UUID v1

One final piece of the puzzle is to make sure we're dealing with UUID v1. For that we can use the following helper function:

```SQL
select is_uuid_v1('025e27b8-aa30-21ed-8cab-123456789112'); -- -> False
select is_uuid_v1('025e27b8-aa30-11ed-8cab-123456789112'); -- -> True
```

This function can be useful in various contexts, for example when creating a partial index:
```SQL
create index on mytbl(my_uuid_col uuid_v1_ops) 
     where is_uuid_v1(my_uuid_col);
```

# Additional functions

There is still some data enclosed within the UUID v1 that might be of interest to the user. Below are those functions:

```SQL
select uuid_v1_get_node_id('00000000-0000-0000-0000-123456789abc');       -- '12:34:56:78:9a:bc'::macaddr
select uuid_v1_get_clock_seq('00000000-0000-1000-9357-000000000000'); -- 4951::int2
select uuid_v1_get_variant('00000000-0000-1000-8000-000000000000');   -- 2::int2
```

# Generating UUID v1 within PostgreSQL

## From timestamptz

It might be desirable to generate a UUID v1 for specific values of its components. These components include:

- timestamp
- clock sequence (usually random)
- node_id (usually MAC address)

It's worth noting, that exposing the MAC address of your server in a UUID can have privacy and potentially security implications. Diving into those is beyond the scope of this write up. 

Another important note is the difference in precision between timestampts in PostgreSQL and those encoded within UUID v1: PostgreSQL is precise down to a microsecond (usec) while UUID v1 is at 100ns (0.1 usec). Thus, care must be taken when reusing a timestamp extracted from a UUID to generate a new one: loss of precision can happen (essentially last ~4 bits are truncated). Additionally, PostgreSQL timestamps are 64bit, while UUID v1 is only 60bit, thus some extremely high and low values of timestamps aren't supported.

Furthermore, `clock_seq` is a 2-byte unsigned integer, but is truncated to `0x3fff` (this is consistent with behavior of the reference implementation in the RFC 4122 but may change in the future).

With all the above notes on mind, lets create a UUID v1:

```SQL
select uuid_v1_create_from_ts(now(), 1234::int2, macaddr'12:23:34:45:56:67') as uuid;
┌──────────────────────────────────────┐
│                 uuid                 │
├──────────────────────────────────────┤
│ 41b86a40-ac7e-11ed-84d2-122334455667 │
└──────────────────────────────────────┘
```

The greatest PostgreSQL `timestamptz` value that can be encoded within a UUID is `30810-06-28 02:48:05.477580 UTC` 
The smallest PostgreSQL `timestamptz` value that can be encoded within a UUID is `1582-10-15 00:00:00.000000 UTC`. This is due to the fact that UUID v1 essentially keeps number of 100ns interval since the date above as an unsigned integer. Thus it can't represent any point in time prior to that.

## From int8

It is also possible to generate a UUID v1 by supplying the timestamp in the native format. That is, the number of 100ns intervals since the beginning of the Grigorian calendar. This is safe, since UUID v1 allocates a total of 60 bits for the timestamp and is unsigned while int8 can safely represent up to 63 bits of positive numbers. The function does however overflow if a value too big is supplied. 

Below is an example invocation of the said function:
```sql
select uuid_v1_create_from_int8(138965709664770710, 3276::int2, '11:22:33:44:55:66'::macaddr);
┌──────────────────────────────────────┐
│       uuid_v1_create_from_int8       │
├──────────────────────────────────────┤
│ a0875a96-b493-11ed-8ccc-112233445566 │
└──────────────────────────────────────┘
```

Thus it can also be practical to be able to extract this integer:

```sql
select uuid_v1_get_timestamp_as_int8('a0875a96-b493-11ed-8ccc-112233445566');
┌───────────────────────────────┐
│ uuid_v1_get_timestamp_as_int8 │
├───────────────────────────────┤
│            138965709664770710 │
└───────────────────────────────┘
```