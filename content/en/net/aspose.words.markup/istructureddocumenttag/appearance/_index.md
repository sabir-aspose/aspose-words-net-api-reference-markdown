---
title: "Appearance"
second_title: "Aspose.Words for .NET"
description: "Discover the IStructuredDocumentTag Appearance property to customize and enhance your structured document tags for improved user experience."
type: docs
url: "/net/aspose.words.markup/istructureddocumenttag/appearance/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/istructureddocumenttag/appearance/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:48+00:00"
---
## IStructuredDocumentTag.Appearance property {#istructureddocumenttagappearance-property}

Gets or sets the appearance of the structured document tag.

```csharp
public SdtAppearance Appearance { get; set; }
```

## Examples {#examples}

Shows how to show tag around content.

```csharp
Document doc = new Document(MyDir + "Multi-section structured document tags.docx");
StructuredDocumentTagRangeStart tag =
    doc.GetChild(NodeType.StructuredDocumentTagRangeStart, 0, true) as StructuredDocumentTagRangeStart;

if (tag.Appearance == SdtAppearance.Hidden)
    tag.Appearance = SdtAppearance.Tags;
```

### See Also {#see-also}

* enum [SdtAppearance](../../sdtappearance/)
* interface [IStructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
