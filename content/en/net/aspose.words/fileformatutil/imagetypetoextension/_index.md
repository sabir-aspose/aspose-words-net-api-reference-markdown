---
title: "ImageTypeToExtension"
second_title: "Aspose.Words for .NET"
description: "Convert Aspose.Words image types to file extensions effortlessly with the FileFormatUtil method. Get accurate, lowercase extensions in seconds!"
type: docs
url: "/net/aspose.words/fileformatutil/imagetypetoextension/"
source_url: "https://reference.aspose.com/words/net/aspose.words/fileformatutil/imagetypetoextension/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:07:48+00:00"
---
## FileFormatUtil.ImageTypeToExtension method {#fileformatutilimagetypetoextension-method}

Converts an Aspose.Words image type enumerated value into a file extension. The returned extension is a lower-case string with a leading dot.

```csharp
public static string ImageTypeToExtension(ImageType imageType)
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| ArgumentException | Throws when cannot convert. |

## Examples {#examples}

Shows how to extract images from a document, and save them to the local file system as individual files.

```csharp
Document doc = new Document(MyDir + "Images.docx");

// Get the collection of shapes from the document,
// and save the image data of every shape with an image as a file to the local file system.
NodeCollection shapes = doc.GetChildNodes(NodeType.Shape, true);

Assert.That(shapes.Count(s => ((Shape)s).HasImage), Is.EqualTo(9));

int imageIndex = 0;
foreach (Shape shape in shapes.OfType<Shape>())
{
    if (shape.HasImage)
    {
        // The image data of shapes may contain images of many possible image formats. 
        // We can determine a file extension for each image automatically, based on its format.
        string imageFileName =
            $"File.ExtractImages.{imageIndex}{FileFormatUtil.ImageTypeToExtension(shape.ImageData.ImageType)}";
        shape.ImageData.Save(ArtifactsDir + imageFileName);
        imageIndex++;
    }
}
```

### See Also {#see-also}

* enum [ImageType](../../../aspose.words.drawing/imagetype/)
* class [FileFormatUtil](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
