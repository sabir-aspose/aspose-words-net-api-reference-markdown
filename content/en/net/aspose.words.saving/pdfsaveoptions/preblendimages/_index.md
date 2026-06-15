---
title: "PreblendImages"
second_title: "Aspose.Words for .NET"
description: "Discover PdfSaveOptions' PreblendImages property. Easily control transparent image blending for enhanced document quality and visual appeal."
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/preblendimages/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/preblendimages/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:58+00:00"
---
## PdfSaveOptions.PreblendImages property {#pdfsaveoptionspreblendimages-property}

Gets or sets a value determining whether or not to preblend transparent images with black background color.

```csharp
public bool PreblendImages { get; set; }
```

## Remarks {#remarks}

Preblending images may improve PDF document visual appearance in Adobe Reader and remove anti-aliasing artifacts.

In order to properly display preblended images, PDF viewer application must support /Matte entry in soft-mask image dictionary. Also preblending images may decrease PDF rendering performance.

The default value is `false`.

## Examples {#examples}

Shows how to preblend images with transparent backgrounds while saving a document to PDF.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.InsertImage(ImageDir + "Transparent background logo.png");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions options = new PdfSaveOptions();
// Set the "PreblendImages" property to "true" to preblend transparent images
// with a background, which may reduce artifacts.
// Set the "PreblendImages" property to "false" to render transparent images normally.
options.PreblendImages = preblendImages;

doc.Save(ArtifactsDir + "PdfSaveOptions.PreblendImages.pdf", options);
```

### See Also {#see-also}

* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
