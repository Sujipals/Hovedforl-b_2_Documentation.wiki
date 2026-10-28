# Client-server APIs and JSON

A client sends an HTTP request to a server endpoint. The server validates the request, performs the operation, and returns a status code and often a response body. JSON is a common text format for structured data.

A JSON parsing method converts JSON text/response content into a JavaScript object or a typed C# object. “Parsing” means interpreting serialized text according to a format; the resulting data can then be inspected by the program.

Use meaningful status codes, handle non-success responses, validate input on the server, and do not trust client-side checks alone. For downloads, a server endpoint may return file bytes with an appropriate content type and filename.
