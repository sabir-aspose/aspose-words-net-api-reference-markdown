---
title: "MaxImageResolution"
second_title: "Aspose.Words for .NET"
description: "Control the quality of your exported raster images with the SvgSaveOptions MaxImageResolution. Set pixel density for optimal results. Default, 0."
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/maximageresolution/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/maximageresolution/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:41+00:00"
---
## SvgSaveOptions.MaxImageResolution property {#svgsaveoptionsmaximageresolution-property}

Gets or sets a value in pixels per inch that limits resolution of exported raster images. Default value is zero.

```csharp
public int MaxImageResolution { get; set; }
```

## Remarks {#remarks}

If the value of this property is non-zero, it limits resolution of exported raster images. That is, higher-resolution images are resampled down to the limit and lower-resolution images are exported as is.

If the value of this property is zero, all raster images are exported without resampling.

## Examples {#examples}

Shows how to set limit for image resolution.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

SvgSaveOptions saveOptions = new SvgSaveOptions();
saveOptions.MaxImageResolution = 72;

doc.Save(ArtifactsDir + "SvgSaveOptions.MaxImageResolution.svg", saveOptions);
```

### See Also {#see-also}

* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
