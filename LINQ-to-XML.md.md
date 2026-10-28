# LINQ to XML

LINQ to XML uses `XDocument`, `XElement`, and related classes to load, query, create, update, and delete XML data.

```csharp
XDocument doc = XDocument.Load("products.xml");
var products = doc.Root!.Elements("Product")
    .Where(p => (decimal?)p.Element("Price") >= 5000m);
```

Typical CRUD workflow:
1. Load an XML document.
2. Find the relevant element using `Elements`, `Element`, and predicates.
3. Add a new `XElement` for a new product.
4. Update an element's value.
5. Remove the selected element with `Remove()`.
6. Save the document and reload it to verify persistence.

Guard against missing elements and malformed numeric values. Do not assume an element exists just because it exists in one sample XML file.
