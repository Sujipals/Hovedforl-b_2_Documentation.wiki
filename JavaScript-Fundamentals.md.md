# JavaScript fundamentals

JavaScript adds behaviour to a web page. Variables can be declared with `const` or `let`; functions accept parameters and can return values. Use `const` by default when the binding will not be reassigned and `let` when reassignment is needed.

```javascript
function buildDownloadUrl(baseUrl, fileName) {
    return baseUrl + "/api/files/download/" + encodeURIComponent(fileName);
}
```

`encodeURIComponent` encodes characters in a value so they can safely be included as one URL component. It does not validate permissions or make an endpoint secure by itself.
