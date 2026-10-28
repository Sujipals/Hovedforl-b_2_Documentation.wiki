# Performance and indexes

An index helps the database locate rows without scanning the whole table in some cases. Indexes can improve reads but consume storage and make inserts/updates/deletes more expensive.

Create indexes based on query patterns and inspect query plans where possible. Index columns commonly used for joins, selective filters, and sorting only when evidence supports it. Avoid adding indexes to every column. Keep statistics and database-specific behaviour in mind.

**Practice:** identify the queries your application runs most often, predict useful indexes, then measure before and after rather than assuming.
