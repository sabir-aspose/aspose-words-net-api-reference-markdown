---
title: "FitImageToShape"
second_title: "Aspose.Words for .NET"
description: "Optimize your images with the FitImageToShape method, ensuring perfect aspect ratio alignment within Shape frames for stunning visual presentations."
type: docs
url: "/net/aspose.words.drawing/imagedata/fitimagetoshape/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/imagedata/fitimagetoshape/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:46+00:00"
---
## ImageData.FitImageToShape method {#imagedatafitimagetoshape-method}

Fits the image data to Shape frame so that the aspect ratio of the image data matches the aspect ratio of Shape frame.

```csharp
public void FitImageToShape()
```

## Examples {#examples}

Shows hot to fit the image data to Shape frame.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert an image shape and leave its orientation in its default state.
Shape shape = builder.InsertShape(ShapeType.Rectangle, 300, 450);
shape.ImageData.SetImage(ImageDir + "Barcode.png");
shape.ImageData.FitImageToShape();

doc.Save(ArtifactsDir + "Shape.FitImageToShape.docx");
```

### See Also {#see-also}

* class [ImageData](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
