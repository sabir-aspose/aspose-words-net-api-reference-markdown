---
title: "UseAntiAliasing"
second_title: "Aspose.Words for .NET"
description: "Discover the SaveOptions UseAntiAliasing property to enhance your rendering quality. Control antialiasing for smoother visuals and improved performance."
type: docs
url: "/net/aspose.words.saving/saveoptions/useantialiasing/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoptions/useantialiasing/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:35+00:00"
---
## SaveOptions.UseAntiAliasing property {#saveoptionsuseantialiasing-property}

Gets or sets a value determining whether or not to use anti-aliasing for rendering.

```csharp
public bool UseAntiAliasing { get; set; }
```

## Remarks {#remarks}

The default value is `false`. When this value is set to `true` anti-aliasing is used for rendering.

This property is used when the document is exported to the following formats: Tiff, Png, Bmp, Jpeg, Emf. When the document is exported to the Html, Mhtml, Epub, Azw3 or Mobi formats this option is used for raster images.

## Examples {#examples}

Shows how to improve the quality of a rendered document with SaveOptions.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Font.Size = 60;
builder.Writeln("Some text.");

SaveOptions options = new ImageSaveOptions(SaveFormat.Jpeg);
doc.Save(ArtifactsDir + "Document.ImageSaveOptions.Default.jpg", options);

options.UseAntiAliasing = true;
options.UseHighQualityRendering = true;

doc.Save(ArtifactsDir + "Document.ImageSaveOptions.HighQuality.jpg", options);
```

### See Also {#see-also}

* class [SaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
