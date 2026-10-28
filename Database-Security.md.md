# Database security

- Use parameterized commands or a safe ORM query API; never concatenate untrusted input into SQL.
- Apply least privilege: the application account should have only the permissions it needs.
- Enforce role-based permissions for sensitive operations; the project requirement discussed was admin-only deletion.
- Validate input, but remember that validation does not replace parameterized SQL or database constraints.
- Keep credentials out of source control; use configuration/secrets management appropriate to the environment.
- Avoid showing raw database exception details to end users.

**SQL injection example to avoid:** building `SELECT ... WHERE Name = '" + userInput + "'`. Use parameters instead. Test malicious-looking input as data and confirm it cannot change the query structure.
