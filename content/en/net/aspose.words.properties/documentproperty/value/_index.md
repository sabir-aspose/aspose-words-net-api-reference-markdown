---
title: "Value"
second_title: "Aspose.Words for .NET"
description: "Discover how to efficiently manage DocumentProperty values\u2014easily retrieve or update property values for enhanced document control and productivity."
type: docs
url: "/net/aspose.words.properties/documentproperty/value/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/documentproperty/value/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:46+00:00"
---
## DocumentProperty.Value property {#documentpropertyvalue-property}

Gets or sets the value of the property.

```csharp
public object Value { get; set; }
```

## Remarks {#remarks}

Cannot be `null`.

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

* class [DocumentProperty](../)
* namespace [Aspose.Words.Properties](../../../aspose.words.properties/)
* assembly [Aspose.Words](../../../)
