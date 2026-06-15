---
title: "BaselineAlignment"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.BaselineAlignment enum for precise font positioning. Enhance your document formatting with optimal vertical alignment options."
type: docs
url: "/net/aspose.words/baselinealignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words/baselinealignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:06+00:00"
---
## BaselineAlignment enumeration {#baselinealignment-enumeration}

Specifies fonts vertical position on a line.

```csharp
public enum BaselineAlignment
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Top | `0` | Aligns along the top of each font. |
| Center | `1` | Aligns the center points of each font. |
| Baseline | `2` | Aligns to the baseline of the paragraph. |
| Bottom | `3` | Aligns to the bottom of each font. |
| Auto | `4` | Baseline is adjusted automatically. |

## Examples {#examples}

Shows how to set fonts vertical position on a line.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

ParagraphFormat format = doc.FirstSection.Body.Paragraphs[0].ParagraphFormat;
if (format.BaselineAlignment == BaselineAlignment.Auto)
{                
    format.BaselineAlignment = BaselineAlignment.Top;
}

doc.Save(ArtifactsDir + "ParagraphFormat.ParagraphBaselineAlignment.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
