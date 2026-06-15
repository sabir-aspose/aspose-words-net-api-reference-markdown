---
title: "Appearance"
second_title: "Aspose.Words for .NET"
description: "Discover how to customize the appearance of StructuredDocumentTagRangeStart for enhanced document formatting and improved readability."
type: docs
url: "/net/aspose.words.markup/structureddocumenttagrangestart/appearance/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttagrangestart/appearance/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:02+00:00"
---
## StructuredDocumentTagRangeStart.Appearance property {#structureddocumenttagrangestartappearance-property}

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
* class [StructuredDocumentTagRangeStart](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
