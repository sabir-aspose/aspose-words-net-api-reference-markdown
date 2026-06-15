---
title: "IsImage"
second_title: "Aspose.Words for .NET"
description: "Discover if a shape is an image with ShapeBase's IsImage property. Easily identify image shapes for enhanced design flexibility and functionality."
type: docs
url: "/net/aspose.words.drawing/shapebase/isimage/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/isimage/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:30+00:00"
---
## ShapeBase.IsImage property {#shapebaseisimage-property}

Returns `true` if this shape is an image shape.

```csharp
public bool IsImage { get; }
```

## Examples {#examples}

Shows how to open an HTML document with images from a stream using a base URI.

```csharp
using (Stream stream = File.OpenRead(MyDir + "Document.html"))
{
    // Pass the URI of the base folder while loading it
    // so that any images with relative URIs in the HTML document can be found.
    LoadOptions loadOptions = new LoadOptions();
    loadOptions.BaseUri = ImageDir;

    Document doc = new Document(stream, loadOptions);

    // Verify that the first shape of the document contains a valid image.
    Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

    Assert.That(shape.IsImage, Is.True);
    Assert.That(shape.ImageData.ImageBytes, Is.Not.Null);
    Assert.That(ConvertUtil.PointToPixel(shape.Width), Is.EqualTo(32.0).Within(0.01));
    Assert.That(ConvertUtil.PointToPixel(shape.Height), Is.EqualTo(32.0).Within(0.01));
}
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
