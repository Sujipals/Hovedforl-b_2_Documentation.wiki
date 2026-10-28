# Blazor components and state

A Blazor component typically combines Razor markup with C# logic. Parameters pass data from a parent to a child; event callbacks can send actions back up. Component-local state represents data needed for rendering.

Remembered FitnessCenterBlazor components included `LanguageSelector`, `DatabaseStatus`, `TableSelector`, `CrudForm`, and `DynamicTable`. Together, these suggest responsibilities such as language selection, connection status, selecting a table, entering CRUD data, and displaying rows; confirm exact behaviour from the source.

Avoid duplicating the same state in several components without a clear reason. When an event changes state, ensure the component re-renders appropriately. Keep database operations out of presentational components where possible.
