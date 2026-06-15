---
title: "ImageResolution"
second_title: "Aspose.Words for .NET"
description: "Optimize your Markdown exports with the ImageResolution property, setting custom output resolutions for sharper images. Default, 96 dpi."
type: docs
url: "/net/aspose.words.saving/markdownsaveoptions/imageresolution/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownsaveoptions/imageresolution/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:14+00:00"
---
## MarkdownSaveOptions.ImageResolution property {#markdownsaveoptionsimageresolution-property}

Specifies the output resolution for images when exporting to Markdown. Default is `96 dpi`.

```csharp
public int ImageResolution { get; set; }
```

## Examples {#examples}

Shows how to set the output resolution for images.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
saveOptions.ImageResolution = 300;

doc.Save(ArtifactsDir + "MarkdownSaveOptions.ImageResolution.md", saveOptions);
```

### See Also {#see-also}

* class [MarkdownSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
