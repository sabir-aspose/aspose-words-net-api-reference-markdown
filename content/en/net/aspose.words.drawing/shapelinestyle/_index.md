---
title: "ShapeLineStyle"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Drawing.ShapeLineStyle enum to enhance your document design with customizable compound line styles for shapes."
type: docs
url: "/net/aspose.words.drawing/shapelinestyle/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapelinestyle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:09+00:00"
---
## ShapeLineStyle enumeration {#shapelinestyle-enumeration}

Specifies the compound line style of a [`Shape`](../shape/).

```csharp
public enum ShapeLineStyle
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Single | `0` | Single line. |
| Double | `1` | Double lines of equal width. |
| ThickThin | `2` | Double lines, one thick, one thin. |
| ThinThick | `3` | Double lines, one thin, one thick. |
| Triple | `4` | Three lines, thin, thick, thin. |
| Default | `0` | Default value is Single. |

## Examples {#examples}

Shows how change stroke properties.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Shape shape = builder.InsertShape(ShapeType.Rectangle, RelativeHorizontalPosition.LeftMargin, 100,
    RelativeVerticalPosition.TopMargin, 100, 200, 200, WrapType.None);

// Basic shapes, such as the rectangle, have two visible parts.
// 1 -  The fill, which applies to the area within the outline of the shape:
shape.Fill.ForeColor = Color.White;

// 2 -  The stroke, which marks the outline of the shape:
// Modify various properties of this shape's stroke.
Stroke stroke = shape.Stroke;
stroke.On = true;
stroke.Weight = 5;
stroke.Color = Color.Red;
stroke.DashStyle = DashStyle.ShortDashDotDot;
stroke.JoinStyle = JoinStyle.Miter;
stroke.EndCap = EndCap.Square;
stroke.LineStyle = ShapeLineStyle.Triple;
stroke.Fill.TwoColorGradient(Color.Red, Color.Blue, GradientStyle.Vertical, GradientVariant.Variant1);

doc.Save(ArtifactsDir + "Shape.Stroke.docx");
```

### See Also {#see-also}

* property [LineStyle](../stroke/linestyle/)
* namespace [Aspose.Words.Drawing](../../aspose.words.drawing/)
* assembly [Aspose.Words](../../)
