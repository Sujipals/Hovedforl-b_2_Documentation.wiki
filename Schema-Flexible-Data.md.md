# Schema-flexible and nested data

Product information can have common fields (name, price, category) and category-specific specifications (for example, laptop RAM or monitor resolution). A relational model can represent these with related tables, optional columns, or a carefully designed specifications table; JSON/XML can represent nested data more flexibly. Each choice has trade-offs in validation, queryability, and consistency.

For grouping and charting, first calculate a clear summary (for example, total units sold by category), then pass labels and numeric values to the chart component. Keep data transformation separate from visual rendering.

**Practice:** query products by brand (such as Lenovo), group products by category, sum `UnitsSold`, and explain how your data model stores category-specific specifications. Verify the actual project schema before claiming a particular structure.
