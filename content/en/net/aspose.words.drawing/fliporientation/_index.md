---
title: "FlipOrientation"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Drawing.FlipOrientation enum for versatile shape orientation options. Enhance your document design with flexible customization!"
type: docs
url: "/net/aspose.words.drawing/fliporientation/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fliporientation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:10+00:00"
---
## FlipOrientation enumeration {#fliporientation-enumeration}

Possible values for the orientation of a shape.

```csharp
[Flags]
public enum FlipOrientation
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | Coordinates are not flipped. |
| Horizontal | `1` | Flip along the y-axis, reversing the x-coordinates. |
| Vertical | `2` | Flip along the x-axis, reversing the y-coordinates. |
| Both | `3` | Flip along both the y- and x-axis. |

## Examples {#examples}

Shows how to flip a shape on an axis.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert an image shape and leave its orientation in its default state.
Shape shape = builder.InsertShape(ShapeType.Rectangle, RelativeHorizontalPosition.LeftMargin, 100,
    RelativeVerticalPosition.TopMargin, 100, 100, 100, WrapType.None);
shape.ImageData.SetImage(ImageDir + "Logo.jpg");

Assert.That(shape.FlipOrientation, Is.EqualTo(FlipOrientation.None));

shape = builder.InsertShape(ShapeType.Rectangle, RelativeHorizontalPosition.LeftMargin, 250,
    RelativeVerticalPosition.TopMargin, 100, 100, 100, WrapType.None);
shape.ImageData.SetImage(ImageDir + "Logo.jpg");

// Set the "FlipOrientation" property to "FlipOrientation.Horizontal" to flip the second shape on the y-axis,
// making it into a horizontal mirror image of the first shape.
shape.FlipOrientation = FlipOrientation.Horizontal;

shape = builder.InsertShape(ShapeType.Rectangle, RelativeHorizontalPosition.LeftMargin, 100,
    RelativeVerticalPosition.TopMargin, 250, 100, 100, WrapType.None);
shape.ImageData.SetImage(ImageDir + "Logo.jpg");

// Set the "FlipOrientation" property to "FlipOrientation.Horizontal" to flip the third shape on the x-axis,
// making it into a vertical mirror image of the first shape.
shape.FlipOrientation = FlipOrientation.Vertical;

shape = builder.InsertShape(ShapeType.Rectangle, RelativeHorizontalPosition.LeftMargin, 250,
    RelativeVerticalPosition.TopMargin, 250, 100, 100, WrapType.None);
shape.ImageData.SetImage(ImageDir + "Logo.jpg");

// Set the "FlipOrientation" property to "FlipOrientation.Horizontal" to flip the fourth shape on both the x and y axes,
// making it into a horizontal and vertical mirror image of the first shape.
shape.FlipOrientation = FlipOrientation.Both;

doc.Save(ArtifactsDir + "Shape.FlipShapeOrientation.docx");
```

### See Also {#see-also}

* property [FlipOrientation](../shapebase/fliporientation/)
* namespace [Aspose.Words.Drawing](../../aspose.words.drawing/)
* assembly [Aspose.Words](../../)
