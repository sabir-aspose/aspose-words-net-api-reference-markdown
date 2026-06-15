---
title: "SharedDocument"
second_title: "Aspose.Words for .NET"
description: "Discover the BuiltInDocumentProperties SharedDocument feature that reveals if your document is shared, enhancing collaboration and accessibility."
type: docs
url: "/net/aspose.words.properties/builtindocumentproperties/shareddocument/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/builtindocumentproperties/shareddocument/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:29+00:00"
---
## BuiltInDocumentProperties.SharedDocument property {#builtindocumentpropertiesshareddocument-property}

Indicates whether the document is a shared document.

```csharp
public bool SharedDocument { get; }
```

## Remarks {#remarks}

Aspose.Words does not update this property.

## Examples {#examples}

Shows how to get extended properties.

```csharp
Document doc = new Document(MyDir + "Extended properties.docx");
Assert.That(doc.BuiltInDocumentProperties.ScaleCrop, Is.True);
Assert.That(doc.BuiltInDocumentProperties.SharedDocument, Is.True);
Assert.That(doc.BuiltInDocumentProperties.HyperlinksChanged, Is.True);
```

### See Also {#see-also}

* class [BuiltInDocumentProperties](../)
* namespace [Aspose.Words.Properties](../../../aspose.words.properties/)
* assembly [Aspose.Words](../../../)
