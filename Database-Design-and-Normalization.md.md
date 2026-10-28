# Database design and normalization

A relational database stores data in tables connected by keys. A primary key identifies a row; a foreign key references a row in another table.

- **1NF:** each field holds an atomic value and rows are identifiable.
- **2NF:** in 1NF, and every non-key attribute depends on the whole candidate key (important with composite keys).
- **3NF:** in 2NF, and non-key attributes do not depend transitively on a key through another non-key attribute.

Normalization reduces update anomalies and unnecessary duplication. Do not normalize mechanically without understanding the domain. Model relationships explicitly (one-to-many, many-to-many through a junction table) and define deletion/update behaviour intentionally.

**Exam prompts:** Give an example of an update anomaly. Why should a membership type usually be stored once rather than copied into every member row? What does a foreign key protect?
