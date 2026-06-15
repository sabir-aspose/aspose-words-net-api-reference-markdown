---
title: "GetShapeRenderer"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase GetShapeRenderer method to effortlessly create and render shapes as images, enhancing your design projects with ease."
type: docs
url: "/net/aspose.words.drawing/shapebase/getshaperenderer/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/getshaperenderer/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:18+00:00"
---
## ShapeBase.GetShapeRenderer method {#shapebasegetshaperenderer-method}

Creates and returns an object that can be used to render this shape into an image.

```csharp
public ShapeRenderer GetShapeRenderer()
```

### Return Value {#return-value}

The renderer object for this shape.

## Remarks {#remarks}

This method just invokes the [`ShapeRenderer`](../../../aspose.words.rendering/shaperenderer/) constructor and passes this object as a parameter.

## Examples {#examples}

Shows how to use a shape renderer to export shapes to files in the local file system.

```csharp
Document doc = new Document(MyDir + "Various shapes.docx");
Shape[] shapes = doc.GetChildNodes(NodeType.Shape, true).OfType<Shape>().ToArray();

Assert.That(shapes.Length, Is.EqualTo(7));

// There are 7 shapes in the document, including one group shape with 2 child shapes.
// We will render every shape to an image file in the local file system
// while ignoring the group shapes since they have no appearance.
// This will produce 6 image files.
foreach (Shape shape in doc.GetChildNodes(NodeType.Shape, true).OfType<Shape>())
{
    ShapeRenderer renderer = shape.GetShapeRenderer();
    ImageSaveOptions options = new ImageSaveOptions(SaveFormat.Png);
    renderer.Save(ArtifactsDir + $"Shape.RenderAllShapes.{shape.Name}.png", options);
}
```

### See Also {#see-also}

* class [ShapeRenderer](../../../aspose.words.rendering/shaperenderer/)
* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
