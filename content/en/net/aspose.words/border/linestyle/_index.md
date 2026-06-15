---
title: "LineStyle"
second_title: "Aspose.Words for .NET"
description: "Customize your design with the Border LineStyle property, allowing you to easily get or set unique border styles for enhanced visual appeal."
type: docs
url: "/net/aspose.words/border/linestyle/"
source_url: "https://reference.aspose.com/words/net/aspose.words/border/linestyle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:44+00:00"
---
## Border.LineStyle property {#borderlinestyle-property}

Gets or sets the border style.

```csharp
public LineStyle LineStyle { get; set; }
```

## Remarks {#remarks}

If you set line style to none, then line width is automatically changed to zero.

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

* enum [LineStyle](../../linestyle/)
* class [Border](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
