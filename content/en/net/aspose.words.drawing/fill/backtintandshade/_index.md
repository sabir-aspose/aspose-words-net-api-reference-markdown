---
title: "BackTintAndShade"
second_title: "Aspose.Words for .NET"
description: "Adjust the BackTintAndShade property to effortlessly lighten or darken your background color, enhancing your design's visual appeal and user experience."
type: docs
url: "/net/aspose.words.drawing/fill/backtintandshade/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/backtintandshade/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:50+00:00"
---
## Fill.BackTintAndShade property {#fillbacktintandshade-property}

Gets or sets a double value that lightens or darkens the background color.

```csharp
public double BackTintAndShade { get; set; }
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | Throw if set this property to a value less than -1 or more than 1. |

## Remarks {#remarks}

The allowed values are in the range from -1 (the darkest) to 1 (the lightest) for this property.

Zero (0) is neutral.

## Examples {#examples}

Shows how to set theme color for foreground/background shape color.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.RoundRectangle, 80, 80);

Fill fill = shape.Fill;
fill.ForeThemeColor = ThemeColor.Dark1;
fill.BackThemeColor = ThemeColor.Background2;

// Note: do not use "BackThemeColor" and "BackTintAndShade" for font fill.
if (fill.BackTintAndShade == 0)
    fill.BackTintAndShade = 0.2;

doc.Save(ArtifactsDir + "Shape.FillThemeColor.docx");
```

### See Also {#see-also}

* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
