# Fitness Center File Client

## Remembered project context
The project was a client/server file workflow for uploading and downloading files. The client UI listed server-side files with download actions, and a server API included a `FilesController`. A JavaScript function named `downloadFile(fileName)` was discussed.

Example URL construction:
```javascript
function downloadFile(fileName) {
    const url = API_BASE_URL + "/api/files/download/" + encodeURIComponent(fileName);
    window.location.href = url;
}
```

- `API_BASE_URL` is the base address of the API.
- `encodeURIComponent(fileName)` encodes the filename as a URL component.
- `window.location.href = url` navigates the browser to that URL; for a file endpoint, the browser may download the response depending on the response headers.

## Walkthrough checklist
1. Explain the upload request and how the server receives the file.
2. Explain where the file is stored and how the server lists available files.
3. Trace a download click from the UI to the API endpoint.
4. Explain URL encoding and why filenames may contain spaces or special characters.
5. Explain server-side filename validation, path traversal prevention, size limits, and authorization.
6. Explain what happens when the file does not exist or the server returns an error.

The exact endpoint routes, storage path, and request code must be checked against the current source files.
