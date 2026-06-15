---
title: "ImageBinarizationMethod"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.ImageBinarizationMethod enum for effective image binarization. Optimize your document processing with advanced techniques."
type: docs
url: "/net/aspose.words.saving/imagebinarizationmethod/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/imagebinarizationmethod/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:51:37+00:00"
---
## ImageBinarizationMethod enumeration {#imagebinarizationmethod-enumeration}

Specifies the method used to binarize image.

```csharp
public enum ImageBinarizationMethod
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Threshold | `0` | Specifies threshold method. |
| FloydSteinbergDithering | `1` | Specifies dithering using Floyd-Steinberg error diffusion method. |

## Examples {#examples}

Shows how to set the TIFF binarization error threshold when using the Floyd-Steinberg method to render a TIFF image.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.ParagraphFormat.Style = doc.Styles["Heading 1"];
builder.Writeln("Hello world!");
builder.InsertImage(ImageDir + "Logo.jpg");

// When we save the document as a TIFF, we can pass a SaveOptions object to
// adjust the dithering that Aspose.Words will apply when rendering this image.
// The default value of the "ThresholdForFloydSteinbergDithering" property is 128.
// Higher values tend to produce darker images.
ImageSaveOptions options = new ImageSaveOptions(SaveFormat.Tiff)
{
    TiffCompression = TiffCompression.Ccitt3,
    TiffBinarizationMethod = ImageBinarizationMethod.FloydSteinbergDithering,
    ThresholdForFloydSteinbergDithering = 240
};

doc.Save(ArtifactsDir + "ImageSaveOptions.FloydSteinbergDithering.tiff", options);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
