---
title: "ZoomFactor"
second_title: "Aspose.Words for .NET"
description: "Discover PdfSaveOptions' ZoomFactor property to easily adjust document zoom levels in percentages, enhancing your PDF viewing experience."
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/zoomfactor/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/zoomfactor/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:05+00:00"
---
## PdfSaveOptions.ZoomFactor property {#pdfsaveoptionszoomfactor-property}

Gets or sets a value determining zoom factor (in percentages) for a document.

```csharp
public int ZoomFactor { get; set; }
```

## Remarks {#remarks}

This value is used only if [`ZoomBehavior`](../zoombehavior/) is set to ZoomFactor.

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

* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
