---
title: "ToImage"
second_title: "Aspose.Words for .NET"
description: "Unlock the power of the ToImage method in ImageData to easily retrieve images stored in shapes as Image objects. Enhance your projects effortlessly!"
type: docs
url: "/net/aspose.words.drawing/imagedata/toimage/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/imagedata/toimage/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:59+00:00"
---
## ImageData.ToImage method {#imagedatatoimage-method}

Gets the image stored in the shape as a Image object.

```csharp
public Image ToImage()
```

## Remarks {#remarks}

A new Image object is created every time this method is called.

It is the responsibility of the caller to dispose the image object.

## Examples {#examples}

Shows how to save all images from a document to the file system.

```csharp
Document imgSourceDoc = new Document(MyDir + "Images.docx");

// Shapes with the "HasImage" flag set store and display all the document's images.
Shape[] shapesWithImages = imgSourceDoc.GetChildNodes(NodeType.Shape, true).Cast<Shape>()
    .Where(s => s.HasImage).ToArray();

// Go through each shape and save its image.
for (int shapeIndex = 0; shapeIndex < shapesWithImages.Length; ++shapeIndex)
{
    ImageData imageData = shapesWithImages[shapeIndex].ImageData;
    using (FileStream fileStream = File.Create(ArtifactsDir + $"Drawing.SaveAllImages.{shapeIndex + 1}.{imageData.ImageType}"))
        imageData.Save(fileStream);
}
```

### See Also {#see-also}

* class [ImageData](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
