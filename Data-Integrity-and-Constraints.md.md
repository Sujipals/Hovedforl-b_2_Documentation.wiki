# Data integrity and constraints

Constraints move important rules closer to the data:
- `PRIMARY KEY` uniquely identifies rows.
- `FOREIGN KEY` keeps references valid.
- `NOT NULL` requires a value.
- `UNIQUE` prevents duplicates.
- `CHECK` restricts allowed values (where supported).
- `DEFAULT` supplies a default when a value is omitted.

Use transactions when several changes must succeed or fail together. Referential actions such as `RESTRICT`, `CASCADE`, or `SET NULL` have different consequences and should reflect the business rule. If booking history refers to a booking, a restrictive foreign key may intentionally prevent deleting that booking.
