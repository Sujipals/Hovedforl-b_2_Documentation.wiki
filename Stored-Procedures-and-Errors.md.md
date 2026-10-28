# Stored procedures and error handling

A stored procedure is a named database-side routine. It can centralize a multi-step operation, permissions, or a query used by several clients. It is not automatically more secure or faster in every case; parameterization and correct permissions still matter.

In C#, catch database exceptions where the application can provide a useful response, log diagnostic information safely, and preserve the original exception when rethrowing. Do not swallow errors silently. Transactions should protect multi-step operations that must remain consistent.

**Exam prompts:** When would you use a stored procedure? How do parameters help prevent SQL injection? What happens if one step in a transaction fails?
