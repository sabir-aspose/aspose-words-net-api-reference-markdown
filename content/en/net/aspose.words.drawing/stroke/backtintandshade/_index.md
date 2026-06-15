---
title: "BackTintAndShade"
second_title: "Aspose.Words for .NET"
description: "Adjust your stroke background color effortlessly with Stroke BackTintAndShade. Control lightness and darkness for a perfect design finish."
type: docs
url: "/net/aspose.words.drawing/stroke/backtintandshade/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/stroke/backtintandshade/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:41+00:00"
---
## Stroke.BackTintAndShade property {#strokebacktintandshade-property}

Gets or sets a double value that lightens or darkens the stroke background color.

```csharp
public double BackTintAndShade { get; set; }
```

## Remarks {#remarks}

The allowed values are within the range from -1 (the darkest) to 1 (the lightest) for this property. Zero (0) is neutral. Attempting to set this property to a value less than -1 or more than 1 results in ArgumentOutOfRangeException.

## Examples {#examples}

Shows how to set back theme color and tint and shade.

```csharp
Document doc = new Document(MyDir + "Stroke gradient outline.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
Stroke stroke = shape.Stroke;
stroke.BackThemeColor = ThemeColor.Dark2;
stroke.BackTintAndShade = 0.2d;

doc.Save(ArtifactsDir + "Shape.StrokeBackThemeColors.docx");
```

### See Also {#see-also}

* class [Stroke](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
