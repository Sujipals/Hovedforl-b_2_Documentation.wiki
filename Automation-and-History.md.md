# Automation and history

Automation may include scheduled jobs, triggers, stored procedures, or application services. Choose the mechanism based on the rule and operational needs; triggers can enforce database-side behaviour but can also make side effects less visible to developers.

History/audit tables record meaningful changes such as who changed a record, what changed, and when. Decide which fields are required and how long history should be retained. A history table should not accidentally prevent ordinary updates unless that is the intended rule.

**Discuss:** when is a trigger useful? What are the disadvantages of hidden side effects? What should an audit record contain?
