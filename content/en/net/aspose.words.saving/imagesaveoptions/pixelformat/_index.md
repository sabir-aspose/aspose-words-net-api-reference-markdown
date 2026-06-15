---
title: "PixelFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the ImageSaveOptions PixelFormat property to easily customize the pixel format of your generated images for optimal quality and performance."
type: docs
url: "/net/aspose.words.saving/imagesaveoptions/pixelformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/imagesaveoptions/pixelformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:51:52+00:00"
---
## ImageSaveOptions.PixelFormat property {#imagesaveoptionspixelformat-property}

Gets or sets the pixel format for the generated images.

```csharp
public ImagePixelFormat PixelFormat { get; set; }
```

## Remarks {#remarks}

This property has effect only when saving to raster image formats.

The default value is Format32BppArgb.

Pixel format of the output image may differ from the set value because of work of GDI+.

## Examples {#examples}

Shows how to select a bit-per-pixel rate with which to render a document to an image.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.ParagraphFormat.Style = doc.Styles["Heading 1"];
builder.Writeln("Hello world!");
builder.InsertImage(ImageDir + "Logo.jpg");

// When we save the document as an image, we can pass a SaveOptions object to
// select a pixel format for the image that the saving operation will generate.
// Various bit per pixel rates will affect the quality and file size of the generated image.
ImageSaveOptions imageSaveOptions = new ImageSaveOptions(SaveFormat.Png);
imageSaveOptions.PixelFormat = imagePixelFormat;

// We can clone ImageSaveOptions instances.
Assert.That(imageSaveOptions.Clone(), Is.Not.EqualTo(imageSaveOptions));

doc.Save(ArtifactsDir + "ImageSaveOptions.PixelFormat.png", imageSaveOptions);
```

### See Also {#see-also}

* enum [ImagePixelFormat](../../imagepixelformat/)
* class [ImageSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
