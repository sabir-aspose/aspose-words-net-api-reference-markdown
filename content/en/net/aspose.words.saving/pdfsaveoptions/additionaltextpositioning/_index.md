---
title: "AdditionalTextPositioning"
second_title: "Aspose.Words for .NET"
description: "Discover the PdfSaveOptions AdditionalTextPositioning property to control text positioning in PDFs. Enhance your document's layout effortlessly!"
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/additionaltextpositioning/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/additionaltextpositioning/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:35+00:00"
---
## PdfSaveOptions.AdditionalTextPositioning property {#pdfsaveoptionsadditionaltextpositioning-property}

A flag specifying whether to write additional text positioning operators or not.

```csharp
public bool AdditionalTextPositioning { get; set; }
```

## Remarks {#remarks}

If `true`, additional text positioning operators are written to the output PDF. This may help to overcome issues with inaccurate text positioning with some printers. The downside is the increased PDF document size.

The default value is `false`.

## Examples {#examples}

Show how to write additional text positioning operators.

```csharp
Document doc = new Document(MyDir + "Text positioning operators.docx");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions saveOptions = new PdfSaveOptions
{
    TextCompression = PdfTextCompression.None,

    // Set the "AdditionalTextPositioning" property to "true" to attempt to fix incorrect
    // element positioning in the output PDF, should there be any, at the cost of increased file size.
    // Set the "AdditionalTextPositioning" property to "false" to render the document as usual.
    AdditionalTextPositioning = applyAdditionalTextPositioning
};

doc.Save(ArtifactsDir + "PdfSaveOptions.AdditionalTextPositioning.pdf", saveOptions);
```

### See Also {#see-also}

* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
