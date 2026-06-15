---
title: "TextRenderingHint"
second_title: "Aspose.Words for .NET"
description: "Discover the GraphicsQualityOptions TextRenderingHint property for optimal text rendering in your graphics. Enhance visual quality and performance today!"
type: docs
url: "/net/aspose.words.saving/graphicsqualityoptions/textrenderinghint/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/graphicsqualityoptions/textrenderinghint/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:27+00:00"
---
## GraphicsQualityOptions.TextRenderingHint property {#graphicsqualityoptionstextrenderinghint-property}

Gets or sets the rendering mode for text associated with this Graphics.

```csharp
public TextRenderingHint? TextRenderingHint { get; set; }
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
