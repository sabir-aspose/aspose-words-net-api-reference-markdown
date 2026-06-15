---
title: "BuiltInDocumentProperties"
second_title: "Aspose.Words for .NET"
description: "Explore the BuiltInDocumentProperties property to access essential document properties, enhancing your document management and efficiency."
type: docs
url: "/net/aspose.words/document/builtindocumentproperties/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/builtindocumentproperties/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:10+00:00"
---
## Document.BuiltInDocumentProperties property {#documentbuiltindocumentproperties-property}

Returns a collection that represents all the built-in document properties of the document.

```csharp
public BuiltInDocumentProperties BuiltInDocumentProperties { get; }
```

## Examples {#examples}

Shows how to work with built-in document properties.

```csharp
Document doc = new Document(MyDir + "Properties.docx");

// The "Document" object contains some of its metadata in its members.
Console.WriteLine($"Document filename:\n\t \"{doc.OriginalFileName}\"");

// The document also stores metadata in its built-in properties.
// Each built-in property is a member of the document's "BuiltInDocumentProperties" object.
Console.WriteLine("Built-in Properties:");
foreach (DocumentProperty docProperty in doc.BuiltInDocumentProperties)
{
    Console.WriteLine(docProperty.Name);
    Console.WriteLine($"\tType:\t{docProperty.Type}");

    // Some properties may store multiple values.
    if (docProperty.Value is ICollection<object>)
    {
        foreach (object value in docProperty.Value as ICollection<object>)
            Console.WriteLine($"\tValue:\t\"{value}\"");
    }
    else
    {
        Console.WriteLine($"\tValue:\t\"{docProperty.Value}\"");
    }
}
```

### See Also {#see-also}

* class [BuiltInDocumentProperties](../../../aspose.words.properties/builtindocumentproperties/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
