---
title: "StringFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the GraphicsQualityOptions StringFormat property for enhanced text layout control, including alignment, ellipsis, and OpenType features for better display."
type: docs
url: "/net/aspose.words.saving/graphicsqualityoptions/stringformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/graphicsqualityoptions/stringformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:26+00:00"
---
## GraphicsQualityOptions.StringFormat property {#graphicsqualityoptionsstringformat-property}

Gets or sets text layout information (such as alignment, orientation and tab stops) display manipulations (such as ellipsis insertion and national digit substitution) and OpenType features.

```csharp
public StringFormat StringFormat { get; set; }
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
