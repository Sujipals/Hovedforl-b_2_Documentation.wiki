# Lifecycle, async and custom controls

Component lifecycle methods let a component initialize data, react to parameter changes, and perform cleanup. Use asynchronous lifecycle methods for asynchronous loading where appropriate. Do not block the UI thread on long-running operations.

Forms should use clear labels, validation messages, disabled/loading states where useful, and understandable success/error feedback. Custom controls should have a clear API: parameters for inputs and callbacks for user actions.

**Practice:** explain when initial data is loaded, how a failed database call is surfaced, and how the GUI prevents duplicate submissions while a request is running.
