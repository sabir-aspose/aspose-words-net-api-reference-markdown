---
title: "Rotation"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase Rotation property, easily define and customize rotation angles for your shapes, enhancing your design's precision and creativity."
type: docs
url: "/net/aspose.words.drawing/shapebase/rotation/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/rotation/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:49+00:00"
---
## ShapeBase.Rotation property {#shapebaserotation-property}

Defines the angle (in degrees) that a shape is rotated. Positive value corresponds to clockwise rotation angle.

```csharp
public double Rotation { get; set; }
```

## Remarks {#remarks}

The default value is 0.

## Examples {#examples}

Shows how to insert and rotate an image.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a shape with an image.
Shape shape = builder.InsertImage(ImageDir + "Logo.jpg");
Assert.That(shape.CanHaveImage, Is.True);
Assert.That(shape.HasImage, Is.True);

// Rotate the image 45 degrees clockwise.
shape.Rotation = 45;

doc.Save(ArtifactsDir + "Shape.Rotate.docx");
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
