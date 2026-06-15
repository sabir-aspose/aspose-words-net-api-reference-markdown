---
title: "Borders"
second_title: "Aspose.Words for .NET"
description: "Discover the ParagraphFormat Borders property to easily manage and customize your paragraph borders, enhancing document aesthetics and readability."
type: docs
url: "/net/aspose.words/paragraphformat/borders/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraphformat/borders/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:33+00:00"
---
## ParagraphFormat.Borders property {#paragraphformatborders-property}

Gets collection of borders of the paragraph.

```csharp
public BorderCollection Borders { get; }
```

## Examples {#examples}

Shows how to insert a paragraph with a top border.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Border topBorder = builder.ParagraphFormat.Borders.Top;
topBorder.LineWidth = 4.0d;
topBorder.LineStyle = LineStyle.DashSmallGap;
// Set ThemeColor only when LineWidth or LineStyle setted.
topBorder.ThemeColor = ThemeColor.Accent1;
topBorder.TintAndShade = 0.25d;

builder.Writeln("Text with a top border.");

doc.Save(ArtifactsDir + "Border.ParagraphTopBorder.docx");
```

### See Also {#see-also}

* class [BorderCollection](../../bordercollection/)
* class [ParagraphFormat](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
