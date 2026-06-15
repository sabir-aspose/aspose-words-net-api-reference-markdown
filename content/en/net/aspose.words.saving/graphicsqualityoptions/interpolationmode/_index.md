---
title: "InterpolationMode"
second_title: "Aspose.Words for .NET"
description: "Discover the GraphicsQualityOptions InterpolationMode property to easily customize your graphics' interpolation settings for enhanced visual quality."
type: docs
url: "/net/aspose.words.saving/graphicsqualityoptions/interpolationmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/graphicsqualityoptions/interpolationmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:24+00:00"
---
## GraphicsQualityOptions.InterpolationMode property {#graphicsqualityoptionsinterpolationmode-property}

Gets or sets the interpolation mode associated with this Graphics.

```csharp
public InterpolationMode? InterpolationMode { get; set; }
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
