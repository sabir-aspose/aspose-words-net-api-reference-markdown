---
title: "BaselineAlignment"
second_title: "Aspose.Words for .NET"
description: "Optimize your text layout with the ParagraphFormat BaselineAlignment property, allowing precise control over font vertical positioning for enhanced readability."
type: docs
url: "/net/aspose.words/paragraphformat/baselinealignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/baselinealignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:32+00:00"
---
## ParagraphFormat.BaselineAlignment property {#paragraphformatbaselinealignment-property}

Gets or sets fonts vertical position on a line.

```csharp
public BaselineAlignment BaselineAlignment { get; set; }
```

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

* enum [BaselineAlignment](../../baselinealignment/)
* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
