---
title: "UseHighQualityRendering"
second_title: "Aspose.Words for .NET"
description: "Optimize your SaveOptions with the UseHighQualityRendering property for superior output. Control rendering speed and quality for perfect results."
type: docs
url: "/net/aspose.words.saving/saveoptions/usehighqualityrendering/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoptions/usehighqualityrendering/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:36+00:00"
---
## SaveOptions.UseHighQualityRendering property {#saveoptionsusehighqualityrendering-property}

Gets or sets a value determining whether or not to use high quality (i.e. slow) rendering algorithms.

```csharp
public bool UseHighQualityRendering { get; set; }
```

## Remarks {#remarks}

The default value is `false`.

This property is used when the document is exported to image formats: Tiff, Png, Bmp, Jpeg, Emf.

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
