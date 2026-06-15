---
title: "HighlightColor"
second_title: "Aspose.Words for .NET"
description: "Discover the Font HighlightColor property\u2014easily customize your text's highlight color for enhanced readability and visual appeal. Elevate your design!"
type: docs
url: "/net/aspose.words/font/highlightcolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words/font/highlightcolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:08:06+00:00"
---
## Font.HighlightColor property {#fonthighlightcolor-property}

Gets or sets the highlight (marker) color.

```csharp
public Color HighlightColor { get; set; }
```

## Examples {#examples}

Shows how to format a run of text using its font property.

```csharp
Document doc = new Document();
Run run = new Run(doc, "Hello world!");

Aspose.Words.Font font = run.Font;
font.Name = "Courier New";
font.Size = 36;
font.HighlightColor = Color.Yellow;

doc.FirstSection.Body.FirstParagraph.AppendChild(run);
doc.Save(ArtifactsDir + "Font.CreateFormattedRun.docx");
```

### See Also {#see-also}

* class [Font](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
