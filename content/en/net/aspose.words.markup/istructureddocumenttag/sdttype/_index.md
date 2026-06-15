---
title: "SdtType"
second_title: "Aspose.Words for .NET"
description: "Discover the IStructuredDocumentTag SdtType property to easily identify the type of Structured Document Tags for enhanced document management."
type: docs
url: "/net/aspose.words.markup/istructureddocumenttag/sdttype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/istructureddocumenttag/sdttype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:58+00:00"
---
## IStructuredDocumentTag.SdtType property {#istructureddocumenttagsdttype-property}

Gets type of this **Structured document tag**.

```csharp
public SdtType SdtType { get; }
```

## Examples {#examples}

Shows how to get the type of a structured document tag.

```csharp
Document doc = new Document(MyDir + "Structured document tags.docx");

List<StructuredDocumentTag> tags = doc.GetChildNodes(NodeType.StructuredDocumentTag, true)
    .OfType<StructuredDocumentTag>().ToList();

Assert.That(tags[0].SdtType, Is.EqualTo(SdtType.RepeatingSection));
Assert.That(tags[1].SdtType, Is.EqualTo(SdtType.RepeatingSectionItem));
Assert.That(tags[2].SdtType, Is.EqualTo(SdtType.RichText));
```

### See Also {#see-also}

* enum [SdtType](../../sdttype/)
* interface [IStructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
