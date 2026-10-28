# GUI architecture and rendering

A GUI translates application state into visual controls and translates user actions into events. Separate presentation, business rules, and data access where practical so UI code does not become responsible for every concern.

A useful interaction flow is: user action → event handler → validation/business operation → state update → UI re-render → feedback. Keep controls consistent, label actions clearly, and make errors understandable. Avoid relying only on colour to communicate status.

**Review:** What causes a UI to update? Why separate UI and database access? How would you communicate loading, success, empty, and error states?
