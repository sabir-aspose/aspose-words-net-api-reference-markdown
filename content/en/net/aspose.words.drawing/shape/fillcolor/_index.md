---
title: "FillColor"
second_title: "Aspose.Words for .NET"
description: "Discover the Shape FillColor property to customize your designs with vibrant brush colors that enhance your shapes and elevate your projects."
type: docs
url: "/net/aspose.words.drawing/shape/fillcolor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shape/fillcolor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:43+00:00"
---
## Shape.FillColor property {#shapefillcolor-property}

Defines the brush color that fills the closed path of the shape.

```csharp
public Color FillColor { get; set; }
```

## Remarks {#remarks}

This is a shortcut to the [`Color`](../../fill/color/) property.

The default value is White.

## Examples {#examples}

Shows how to fill a shape with a solid color.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Write some text, and then cover it with a floating shape.
builder.Font.Size = 32;
builder.Writeln("Hello world!");

Shape shape = builder.InsertShape(ShapeType.CloudCallout, RelativeHorizontalPosition.LeftMargin, 25,
    RelativeVerticalPosition.TopMargin, 25, 250, 150, WrapType.None);

// Use the "StrokeColor" property to set the color of the outline of the shape.
shape.StrokeColor = Color.CadetBlue;

// Use the "FillColor" property to set the color of the inside area of the shape.
shape.FillColor = Color.LightBlue;

// The "Opacity" property determines how transparent the color is on a 0-1 scale,
// with 1 being fully opaque, and 0 being invisible.
// The shape fill by default is fully opaque, so we cannot see the text that this shape is on top of.
Assert.That(shape.Fill.Opacity, Is.EqualTo(1.0d));

// Set the shape fill color's opacity to a lower value so that we can see the text underneath it.
shape.Fill.Opacity = 0.3;

doc.Save(ArtifactsDir + "Shape.Fill.docx");
```

### See Also {#see-also}

* class [Shape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
