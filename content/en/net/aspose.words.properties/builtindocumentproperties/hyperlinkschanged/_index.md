---
title: "HyperlinksChanged"
second_title: "Aspose.Words for .NET"
description: "Discover the BuiltInDocumentProperties HyperlinksChanged property, which tracks changes to hyperlinks in your documents for enhanced editing control."
type: docs
url: "/net/aspose.words.properties/builtindocumentproperties/hyperlinkschanged/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/builtindocumentproperties/hyperlinkschanged/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:16+00:00"
---
## BuiltInDocumentProperties.HyperlinksChanged property {#builtindocumentpropertieshyperlinkschanged-property}

Indicates whether hyperlinks in a document were changed.

```csharp
public bool HyperlinksChanged { get; }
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
