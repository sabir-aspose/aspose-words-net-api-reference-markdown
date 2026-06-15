---
title: "Color2"
second_title: "Aspose.Words for .NET"
description: "Discover the Stroke Color2 property\u2014enhance your designs with a customizable second stroke color for vibrant, eye-catching visuals."
type: docs
url: "/net/aspose.words.drawing/stroke/color2/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/stroke/color2/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:44+00:00"
---
## Stroke.Color2 property {#strokecolor2-property}

Defines a second color for a stroke.

```csharp
public Color Color2 { get; set; }
```

## Remarks {#remarks}

The default value for a [`Shape`](../../shape/) is White.

## Examples {#examples}

Shows how to process shape stroke features.

```csharp
Document doc = new Document(MyDir + "Shape stroke pattern border.docx");
Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
Stroke stroke = shape.Stroke;

// Strokes can have two colors, which are used to create a pattern defined by two-tone image data.
// Strokes with a single color do not use the Color2 property.
Assert.That(stroke.Color, Is.EqualTo(Color.FromArgb(255, 128, 0, 0)));
Assert.That(stroke.Color2, Is.EqualTo(Color.FromArgb(255, 255, 255, 0)));

Assert.That(stroke.ImageBytes, Is.Not.Null);
File.WriteAllBytes(ArtifactsDir + "Drawing.StrokePattern.png", stroke.ImageBytes);
```

### See Also {#see-also}

* class [Stroke](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
