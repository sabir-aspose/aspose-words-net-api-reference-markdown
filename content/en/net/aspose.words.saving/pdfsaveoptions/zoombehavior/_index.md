---
title: "ZoomBehavior"
second_title: "Aspose.Words for .NET"
description: "Discover PdfSaveOptions ZoomBehavior, control zoom settings for optimal viewing in PDF viewers. Enhance user experience with tailored document display!"
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/zoombehavior/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/zoombehavior/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:04+00:00"
---
## PdfSaveOptions.ZoomBehavior property {#pdfsaveoptionszoombehavior-property}

Gets or sets a value determining what type of zoom should be applied when a document is opened with a PDF viewer.

```csharp
public PdfZoomBehavior ZoomBehavior { get; set; }
```

## Remarks {#remarks}

The default value is None, i.e. no fit is applied.

## Examples {#examples}

Shows how to set the default zooming that a reader applies when opening a rendered PDF document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
// Set the "ZoomBehavior" property to "PdfZoomBehavior.ZoomFactor" to get a PDF reader to
// apply a percentage-based zoom factor when we open the document with it.
// Set the "ZoomFactor" property to "25" to give the zoom factor a value of 25%.
PdfSaveOptions options = new PdfSaveOptions
{
    ZoomBehavior = PdfZoomBehavior.ZoomFactor,
    ZoomFactor = 25
};

// When we open this document using a reader such as Adobe Acrobat, we will see the document scaled at 1/4 of its actual size.
doc.Save(ArtifactsDir + "PdfSaveOptions.ZoomBehaviour.pdf", options);
```

### See Also {#see-also}

* enum [PdfZoomBehavior](../../pdfzoombehavior/)
* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
