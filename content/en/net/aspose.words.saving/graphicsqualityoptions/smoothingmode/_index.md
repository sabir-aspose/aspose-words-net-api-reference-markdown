---
title: "SmoothingMode"
second_title: "Aspose.Words for .NET"
description: "Discover the GraphicsQualityOptions SmoothingMode property to enhance your rendering quality and elevate your graphics performance effortlessly."
type: docs
url: "/net/aspose.words.saving/graphicsqualityoptions/smoothingmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/graphicsqualityoptions/smoothingmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:25+00:00"
---
## GraphicsQualityOptions.SmoothingMode property {#graphicsqualityoptionssmoothingmode-property}

Gets or sets the rendering quality for this Graphics.

```csharp
public SmoothingMode? SmoothingMode { get; set; }
```

## Examples {#examples}

Shows how to set render quality options while converting documents to image formats.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

GraphicsQualityOptions qualityOptions = new GraphicsQualityOptions
{
    SmoothingMode = SmoothingMode.AntiAlias,
    TextRenderingHint = TextRenderingHint.ClearTypeGridFit,
    CompositingMode = CompositingMode.SourceOver,
    CompositingQuality = CompositingQuality.HighQuality,
    InterpolationMode = InterpolationMode.High,
    StringFormat = StringFormat.GenericTypographic
};

ImageSaveOptions saveOptions = new ImageSaveOptions(SaveFormat.Jpeg);
saveOptions.GraphicsQualityOptions = qualityOptions;

doc.Save(ArtifactsDir + "ImageSaveOptions.GraphicsQuality.jpg", saveOptions);
```

### See Also {#see-also}

* class [GraphicsQualityOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
