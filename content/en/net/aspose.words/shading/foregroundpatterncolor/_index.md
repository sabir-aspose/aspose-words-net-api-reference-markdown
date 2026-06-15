---
title: "ForegroundPatternColor"
second_title: "Aspose.Words for .NET"
description: "Discover the Shading ForegroundPatternColor property to customize your Shading object's foreground color for enhanced design and visual appeal."
type: docs
url: "/net/aspose.words/shading/foregroundpatterncolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words/shading/foregroundpatterncolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:24+00:00"
---
## Shading.ForegroundPatternColor property {#shadingforegroundpatterncolor-property}

Gets or sets the color that’s applied to the foreground of the [`Shading`](../) object.

```csharp
public Color ForegroundPatternColor { get; set; }
```

## Examples {#examples}

Shows how to decorate text with borders and shading.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

BorderCollection borders = builder.ParagraphFormat.Borders;
borders.DistanceFromText = 20;
borders[BorderType.Left].LineStyle = LineStyle.Double;
borders[BorderType.Right].LineStyle = LineStyle.Double;
borders[BorderType.Top].LineStyle = LineStyle.Double;
borders[BorderType.Bottom].LineStyle = LineStyle.Double;

Shading shading = builder.ParagraphFormat.Shading;
shading.Texture = TextureIndex.TextureDiagonalCross;
shading.BackgroundPatternColor = Color.LightCoral;
shading.ForegroundPatternColor = Color.LightSalmon;

builder.Write("This paragraph is formatted with a double border and shading.");
doc.Save(ArtifactsDir + "DocumentBuilder.ApplyBordersAndShading.docx");
```

### See Also {#see-also}

* class [Shading](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
