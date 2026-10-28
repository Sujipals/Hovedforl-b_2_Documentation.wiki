# FitnessCenterDatabase project

## Remembered design context
The project was discussed as a MySQL database used from .NET, with a layered version named `FitnessCenterDatabase_Layered`. The core tables included `bookings`, `classes`, `members`, `membershiptypes`, and `trainers`; later work also involved `bookinghistory` and `payments`. The NuGet provider mentioned was `MySql.Data` 26.7.0, and a `net10.0` project was discussed.

Example membership seed data discussed: Basic 149 kr / 1 month, Premium 299 kr / 1 month, Annual 2999 kr / 12 months.

## Requirements/topics
- Normalize tables and relationships.
- Enforce integrity with keys and constraints.
- Use a layered architecture so UI/business logic/data access are separated.
- Prevent SQL injection with parameterized operations.
- Restrict DELETE to administrators.
- Demonstrate a stored procedure, exception handling, and indexes.
- Understand how `bookinghistory` foreign-key behaviour can block deleting/updating a referenced booking.

## Oral walkthrough
Draw the entity relationships. Trace one create/read/update/delete operation from UI to data access and database. Explain where validation occurs, what the database enforces, how permissions are checked, and how errors are handled. Check exact table definitions and implementation in your SQL scripts before using this as a code-level reference.
