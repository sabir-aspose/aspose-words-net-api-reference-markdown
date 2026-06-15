---
title: "OriginalLoadFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the OriginalLoadFormat property to easily access the format of the original document loaded into your object, enhancing document management."
type: docs
url: "/net/aspose.words/document/originalloadformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/originalloadformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:44+00:00"
---
## Document.OriginalLoadFormat property {#documentoriginalloadformat-property}

Gets the format of the original document that was loaded into this object.

```csharp
public LoadFormat OriginalLoadFormat { get; }
```

## Remarks {#remarks}

If you created a new blank document, returns the Doc value.

## Examples {#examples}

Shows how to retrieve details of a document’s load operation.

```csharp
Document doc = new Document(MyDir + "Document.docx");

Assert.That(doc.OriginalFileName, Is.EqualTo(MyDir + "Document.docx"));
Assert.That(doc.OriginalLoadFormat, Is.EqualTo(LoadFormat.Docx));
```

### See Also {#see-also}

* enum [LoadFormat](../../loadformat/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
