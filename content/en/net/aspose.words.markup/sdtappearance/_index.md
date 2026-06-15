---
title: "SdtAppearance"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Markup.SdtAppearance enum for customizing structured document tag appearances. Enhance your document formatting effortlessly!"
type: docs
url: "/net/aspose.words.markup/sdtappearance/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/sdtappearance/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:02+00:00"
---
## SdtAppearance enumeration {#sdtappearance-enumeration}

Specifies the appearance of a structured document tag.

```csharp
public enum SdtAppearance
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| BoundingBox | `0` | Represents a structured document tag shown as a shaded rectangle or bounding box. |
| Tags | `1` | Represents a structured document tag shown as start and end markers. |
| Hidden | `2` | Represents a structured document tag that is not shown. |
| Default | `0` | Defaults to BoundingBox. |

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

* namespace [Aspose.Words.Markup](../../aspose.words.markup/)
* assembly [Aspose.Words](../../)
