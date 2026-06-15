---
title: "LineWidth"
second_title: "Aspose.Words for .NET"
description: "Adjust the Border LineWidth property to customize border thickness in points, enhancing your design's precision and visual appeal."
type: docs
url: "/net/aspose.words/border/linewidth/"
source_url: "https://reference.aspose.com/words/net/aspose.words/border/linewidth/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:45+00:00"
---
## Border.LineWidth property {#borderlinewidth-property}

Gets or sets the border width in points.

```csharp
public double LineWidth { get; set; }
```

## Remarks {#remarks}

If you set line width greater than zero when line style is none, the line style is automatically changed to single line.

## Examples {#examples}

Shows how to insert a string surrounded by a border into a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Border.Color = Color.Green;
builder.Font.Border.LineWidth = 2.5d;
builder.Font.Border.LineStyle = LineStyle.DashDotStroker;

builder.Write("Text surrounded by green border.");

doc.Save(ArtifactsDir + "Border.FontBorder.docx");
```

### See Also {#see-also}

* class [Border](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
